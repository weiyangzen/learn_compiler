# Research: sources/linux/drivers/net/usb/lan78xx.h

## Purpose
This header defines the LAN78xx USB vendor requests, packet command formats, interrupt bits, register addresses, and bit masks used by `lan78xx.c` to program Microchip LAN7800/LAN7850/LAN7801 Ethernet hardware.

## Important APIs/Data Structures
There are no functions or C structures exported here; the file is a register contract. Important macro families include USB vendor requests (`USB_VENDOR_REQUEST_*`), TX/RX command word fields (`TX_CMD_A_*`, `TX_CMD_B_*`, `RX_CMD_A_*`, `RX_CMD_B_*`, `RX_CMD_C_*`), chip IDs under `ID_REV`, interrupt/status registers (`INT_STS`, `INT_EP_CTL` and `INT_ENP_*`), MAC/FIFO registers (`MAC_CR`, `MAC_RX`, `MAC_TX`, `FCT_*`, `FLOW`), USB configuration (`USB_CFG0`, `USB_CFG1`), dataport selectors, MII access registers, wake registers, multicast address filter helpers (`MAF_*`), wake-up filter helpers (`WUF_*`), and OTP register definitions.

## Control Flow
The header does not execute control flow, but its constants shape every hardware sequence in `lan78xx.c`: probe reset, MAC/PHY setup, RX/TX path start/stop, NAPI RX/TX descriptor parsing, checksum and VLAN offload interpretation, interrupt acknowledgement, EEPROM/OTP access, wake filter programming, and suspend/resume.

## Dependencies
The header uses kernel bit helpers such as `BIT()` through its includers and assumes the Linux fixed-width integer model. It is tightly coupled to the device register layout and to `lan78xx.c`'s use of offsets, masks, and shifts.

## Integration Points
`lan78xx.c` includes this file directly and uses it as the sole symbolic map from driver logic to device hardware. The TX/RX command masks are also the integration point between USB bulk payload layout and the network stack's checksum, VLAN, and TSO metadata.

## Risks
Any incorrect mask, shift, or register offset can silently program the wrong hardware behavior. Some definitions are duplicated, such as `PHY_DEV_ID_REV_SHIFT_` and `GPIO_CFG1_GPIOD6_`, which is harmless for compilation but signals that copy/paste mistakes are possible. Because these macros describe hardware ABI rather than internal implementation details, changes require datasheet validation and runtime tests on affected chip variants.

## Test/Build Signals
Build signals are mostly compile-time: all symbols referenced by `lan78xx.c` must resolve. Runtime validation should cover descriptor parsing, hardware reset, MAC/PHY configuration, interrupt bits, VLAN/multicast dataport writes, EEPROM/OTP reads and writes, and WoL filter programming because those paths exercise the broadest register ranges.
