# Research: sources/linux/drivers/net/usb/asix.h

## Purpose
`asix.h` is the shared private header for the ASIX AX8817X USB Ethernet driver family. It defines vendor command numbers, register bits, private structures, framing state, shared helper prototypes, and the external `ax88172a_info` driver-info record used by the composite `asix` module.

## Important APIs/Data Structures
- `AX_CMD_*` constants define vendor USB control commands for MII access, EEPROM, RX control, node ID, multicast filters, medium mode, GPIO, software reset, PHY select/status, and queue control.
- Register bit masks cover chip codes, PHY select modes, monitor/WOL mode, reset bits, medium mode, RX control, GPIO, EEPROM magic/length, and embedded PHY address.
- `struct asix_data` is a compact buffer stored in `usbnet->data` for multicast filter, MAC address, PHY mode, and LED mode.
- `struct asix_rx_fixup_info` tracks the stateful ASIX RX deframer across URBs.
- `struct asix_common_private` is driver-private state for AX88772-style devices, including PM callbacks, reset callback, MDIO, PHY/phylink objects, PHY address, embedded-PHY flag, chip code, and RX fixup state.
- Function prototypes expose shared command, RX/TX fixup, PHY/MDIO, WOL, EEPROM, multicast, and MAC address helpers from `asix_common.c`.

## Control Flow
This header has no standalone execution. It establishes the interface between `asix_common.c`, `asix_devices.c`, and `ax88172a.c`. Device-specific bind/reset paths call helper prototypes declared here, pass around register constants, and store framing state in the structures declared here.

## Dependencies
The header includes module, netdevice, ethtool, MII, USB, usbnet, CRC32, VLAN, phylib, phylink, and net selftest headers. The ASIX Kconfig option selects `CRC32`, `PHYLINK`, and `AX88796B_PHY`, and the Makefile links all dependent ASIX translation units into one module.

## Integration Points
`asix_devices.c` and `ax88172a.c` include this header for device-specific driver-info records and callbacks. `asix_common.c` implements the declared helpers. `extern const struct driver_info ax88172a_info` lets the main USB device ID table in `asix_devices.c` reference the AX88172A implementation from `ax88172a.c`.

## Risks
The comment on `struct asix_data` says it must not exceed `sizeof(unsigned long[5])`, because it overlays `usbnet->data`; expanding it can corrupt adjacent usbnet state. The RX fixup state must be initialized and freed consistently by all users to avoid stale partial-frame skbs. Shared constants apply to several chip generations, so using the wrong bit or command in a variant path can misconfigure PHY, MAC, or WOL behavior.

## Test/Build Signals
Build signals include successful composite `asix.o` linking with all prototypes resolved and no size regression in `struct asix_data`. Runtime signals come from all ASIX variants: endpoint binding, MAC reads from EEPROM/node ID/platform, MDIO access, RX/TX framing, multicast filtering, WOL/EEPROM ethtool operations, phylink/phylib link negotiation, and PM callbacks.
