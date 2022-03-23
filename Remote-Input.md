# Overview for remote input in yaVDR
```mermaid
flowchart
    A[Fernbedienung] -.-> C{{"Signal\ndurch\nTastendruck"}}
    C -.->  HID(HID Empfänger)
    C -.->  RC(rc-core Empfänger)
    C -.->  LIRC_D("LIRC-Empfänger\nz.B. Atric Ir-WakeupUSB,\nyaUsbIR")
    C -.->  IRMP_D(IRMP-Empfänger)
    C -.-> IRSERVER_D(IR-Server, z.B. Origin Gehäuse)
    C -.-> PS3
    subgraph Fernbedienungempfänger
    subgraph LIRCD
    LIRC_D --> LIRC(lircd)
    end
    subgraph irmp
    IRMP_D --> IRMP_LIRC(irmplircd)
    end

    subgraph irserver
    IRSERVER_D --> IRSERVER(ir-server)
    IRSERVER --> IRSERVER_CFG[["Zuordnung von Tastencodes\n und Tastennamen über\n/usr/share/irtrans/remotes/*.rem"]]
    end

    subgraph ps3-remotes
    PS3 --> PS3REMOTE("ps3-remote@.service")
    end

    subgraph rc-core
    RC --> RC_CONF[["Empfänger werden nach Regeln aus der\n/etc/rc_maps.cfg konfiguriert.\nKeymaps mit Zuordnung von Scancode\n und Tastennamen aus\n/etc/rc_keymaps/\n/lib/udev/rc_keymaps/"]] 
    RC_CONF --> RC_KERNEL(Kernel)
    end
    HID --> K_INPUT[/"/dev/input/eventX"/]
    LIRC --> L2INPUT(lircd2uinput)
    IRSERVER_CFG --> L2INPUT
    IRMP_LIRC --> L2INPUT
    PS3REMOTE --> L2INPUT

    end

    subgraph "Programmatische Eingaben"
    WFE(yavdr-webfrontend\nFernbedienung) --> BACKEND(yavdr-backend)
    LIRCD2UINPUT_SEND_EXAMPLE[[lircd2input-send KEY_OK]] --> LIRCD2UINPUT_SEND("lircd2uinput-send")
    BACKEND -- DBus-API --> L2INPUT
    LIRCD2UINPUT_SEND --> L2INPUT
    end
    
    subgraph "Vereinheitlichte Tastendrücke"
    K_INPUT --> UDEV[["udev-Attribute bestimmen, welche Kernel Input Devices\n eingebunden werden und welche evmap genutz werden soll,\nz.B. durch\n /lib/udev/rules.d/98-eventlircd.rules\n/lib/udev/rules.d/98-eventlircd-names.rules\n"]]
    RC_KERNEL --> K_INPUT
    L2INPUT --> K_INPUT

    UDEV --> EVENTLIRCD_CONF[["Tastennamen umbenennen\nnach Vorgaben aus\n/etc/eventlircd.d/*.evmap"]]
    EVENTLIRCD_CONF --> T{{"Eventlircd (Socket /var/run/lirc/lircd)"}}
    T --> LIRC_EVENT[\Tastendrücke/]
    end
    subgraph Lirc Clients
    LIRC_EVENT --> V(VDR)
    LIRC_EVENT --> X(KODI)
    LIRC_EVENT --> IREXEC(irexec)
    end
```