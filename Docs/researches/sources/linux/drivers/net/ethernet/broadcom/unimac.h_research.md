# Research: sources/linux/drivers/net/ethernet/broadcom/unimac.h

## Purpose
`unimac.h` defines the Broadcom UniMAC register offsets and bit fields shared by Broadcom Ethernet drivers. It provides symbolic names for programming the MAC command register, address registers, maximum frame length, pause/EEE controls, VLAN tag handling, and FIFO/status controls.

## Important APIs/data structures
- `UMAC_CMD` and `CMD_*` bits control TX/RX enablement, speed selection, promiscuous mode, padding/CRC behavior, pause handling, half duplex, loopback, auto configuration, length checks, error discard, and reset.
- `UMAC_MAC0` and `UMAC_MAC1` hold the station MAC address.
- `UMAC_MAX_FRAME_LEN`, `UMAC_PAUSE_QUANTA`, `UMAC_FRM_TAG0`, and `UMAC_FRM_TAG1` configure frame size, flow-control pause quanta, and VLAN tag recognition.
- `UMAC_EEE_CTRL`, `UMAC_EEE_LPI_TIMER`, `UMAC_EEE_WAKE_TIMER`, and `UMAC_EEE_REF_COUNT` define Energy Efficient Ethernet controls and timing.
- FIFO and MACsec-related offsets provide hooks for flush/status and CRC/MACsec programming.

## Control flow
The file has no functions. Driver code uses these constants during MAC initialization, link-mode changes, reset, MTU changes, flow-control configuration, EEE enablement, and status polling.

## Dependencies
The header is self-contained apart from standard integer and bit-operation expectations in including kernel C files. It depends on including drivers supplying MMIO read/write helpers and deciding the UniMAC base address.

## Integration points
Integration is through Broadcom drivers that operate UniMAC blocks, especially platform/SoC Ethernet paths. PHY/link-management code maps negotiated speed, duplex, pause, and EEE settings into `CMD_*` and `EEE_*` fields, while netdev configuration paths update frame length and promiscuous/filter behavior.

## Risks
The speed field uses shifted enum-like values, so callers must combine `CMD_SPEED_*`, `CMD_SPEED_SHIFT`, and `CMD_SPEED_MASK` correctly. Reset has both `CMD_SW_RESET_OLD` and `CMD_SW_RESET`, implying hardware-generation differences. Incorrect pause or EEE bits can cause traffic stalls, unexpected LPI behavior, or interoperability issues.

## Test/build signals
Build signals are successful compilation of UniMAC-consuming Broadcom drivers. Runtime signals include correct MAC address programming, link at 10/100/1000/2500 speeds, TX/RX enablement after reset, MTU changes, promiscuous mode, pause-frame negotiation, and EEE entry/exit without packet loss.
