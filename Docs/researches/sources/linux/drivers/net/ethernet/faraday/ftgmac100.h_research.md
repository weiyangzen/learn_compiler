# Research: sources/linux/drivers/net/ethernet/faraday/ftgmac100.h

## Purpose
`ftgmac100.h` defines the FTGMAC100 register map, interrupt bits, MAC/MDIO/flow-control fields, DMA FIFO controls, and TX/RX descriptor formats used by the Faraday FTGMAC100 driver.

## Important APIs/Data Structures
- Register offsets cover interrupt status/enable, MAC address, multicast hash, TX/RX descriptor bases and poll demand, timers, DMA arbitration, FIFO status, revision/features, RX buffer size, MAC control, PHY MDIO, flow control, Wake-on-LAN, and statistics.
- Interrupt masks group normal RX/TX events, abnormal events, and all enabled events.
- `struct ftgmac100_txdes` is a 16-byte aligned TX descriptor with control/status, checksum/VLAN controls, reserved field, and DMA address.
- `struct ftgmac100_rxdes` is a 16-byte aligned RX descriptor with status/length, checksum/VLAN status, length/type, and DMA address.
- Descriptor bit macros define ownership, first/last segment, buffer lengths, checksum offload, VLAN insertion/extraction, packet-ready flags, multicast/broadcast, and drop-worthy RX errors.

## Control Flow
There is no independent control flow. `ftgmac100.c` uses these definitions to reset and start the MAC, configure DMA rings, perform MDIO transactions, parse RX completion status, prepare TX descriptors, handle interrupts, and configure offloads.

## Dependencies
- The header expects Linux integer types and endian annotations available from the including C file.
- The descriptor layouts are hardware ABI and are used with coherent DMA allocation in `ftgmac100.c`.
- Some bits have variant-specific interpretation, such as end-of-ring masks selected in the C file rather than defined as a single constant here.

## Integration Points
- Included by `ftgmac100.c`.
- Kconfig selects CRC32 and PHY support used alongside the hash and MDIO definitions.
- Aspeed-specific handling in the C file uses `FTGMAC100_REVR_NEW_MDIO_INTERFACE` and `FTGMAC100_TM_DEFAULT`.

## Risks
- Wrong bit definitions cause direct hardware misprogramming, especially descriptor ownership and end-of-ring behavior.
- RX error grouping intentionally excludes checksum offload errors; callers must interpret checksum bits separately.
- Descriptor alignment and little-endian fields must be preserved for DMA hardware.
- Register offsets are shared by several variants but not all fields behave identically across Faraday and Aspeed MACs.

## Test/Build Signals
- Compile coverage comes from building `ftgmac100.c`.
- Runtime validation should confirm interrupt masks, MDIO reads/writes, descriptor ownership transitions, VLAN/checksum offloads, multicast hash programming, and MAC control mode bits.
- Hardware variant tests are important because AST2400/AST2500/AST2600 use some fields differently.
