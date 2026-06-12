# Research: sources/linux/drivers/net/ethernet/atheros/alx/hw.h

## Purpose
This header defines the ALX hardware-facing contract: descriptor formats, descriptor bit fields, hardware stats layout, frame-size limits, interrupt masks, flow-control bits, hardware state, MMIO accessors, and hardware helper prototypes.

## Important APIs/Data Structures
- `struct alx_txd`, `struct alx_rfd`, and `struct alx_rrd` describe transmit, receive-free, and receive-return descriptors.
- `struct alx_hw_stats` is the accumulated hardware MIB statistics block; its field order must match ethtool strings.
- `struct alx_hw` stores PCI/MMIO handles, MAC addresses, MTU, DMA/channel settings, RX control, multicast hash, link state, flow-control, MDIO state, PHY IDs, quirks, and stats.
- Macros define TPD/RRD fields, frame size calculations, queue/vector limits, interrupt masks, RSS modes, and `ALX_GET_FIELD`/`ALX_SET_FIELD`.
- Inline MMIO helpers wrap `readb/readw/readl` and `writeb/writew/writel`.

## Control Flow
The header has no executable driver flow, but its inline MMIO accessors are used directly by `main.c`, `hw.c`, and `ethtool.c`. Descriptor and bit macros define how packets are mapped, completed, and parsed.

## Dependencies
It includes Linux types, MDIO, PCI, VLAN definitions, and local `reg.h`.

## Integration Points
`main.c` uses descriptor layouts and queue/interrupt macros for data path and interrupts. `hw.c` implements all declared hardware helpers and uses `struct alx_hw`. `ethtool.c` depends on stats layout and flow-control constants.

## Risks
Descriptor structures are packed and consumed by hardware, so layout changes are high risk. Stats string alignment is cross-file and must remain ordered. A single high-32-bit descriptor base register constrains DMA allocation strategy in `main.c`, reflected by the descriptor address design here.

## Test/Build Signals
Compile-time checks in the driver validate descriptor alignment and stats size. Runtime signals include correct TX/RX descriptor consumption, checksum/TSO behavior, interrupt classification, and ethtool stats naming.
