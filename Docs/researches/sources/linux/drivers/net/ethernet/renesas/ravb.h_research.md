# Research: sources/linux/drivers/net/ethernet/renesas/ravb.h

## Purpose
`ravb.h` is the shared register, descriptor, queue, timestamp, hardware-capability, and private-state header for the Renesas Ethernet AVB driver. It defines the contract between `ravb_main.c` and `ravb_ptp.c`.

## Important APIs and Data Structures
- `enum ravb_reg` and the many bitfield enums define AVB-DMAC, E-MAC, PTP, interrupt, MDIO, checksum, and GBETH register layout.
- Descriptor structures include `struct ravb_desc`, `struct ravb_rx_desc`, `struct ravb_ex_rx_desc`, and `struct ravb_tx_desc`.
- Queue constants include `RAVB_BE`, `RAVB_NC`, `NUM_RX_QUEUE`, `NUM_TX_QUEUE`, and the default/min/max ring sizes.
- `struct ravb_ptp`, `struct ravb_tstamp_skb`, and `struct ravb_ptp_perout` hold PTP clock, timestamp skb, external timestamp, and periodic output state.
- `struct ravb_hw_info` is the hardware capability table, carrying callbacks and feature flags for Gen2, Gen3, Gen4, RZ/V2M, and GBETH variants.
- `struct ravb_private` is the driver instance state: device pointers, clocks, MDIO bitbang state, DMA descriptor rings, page pools, stats, timestamp queues, NAPI, PHY state, feature flags, reset control, and GTI timing.
- Inline `ravb_read()`/`ravb_write()` plus exported prototypes `ravb_modify()`, `ravb_wait()`, `ravb_ptp_interrupt()`, `ravb_ptp_init()`, and `ravb_ptp_stop()` are the file-local API surface.

## Control Flow
The header itself has no runtime flow, but it shapes driver execution. `ravb_main.c` uses `struct ravb_hw_info` to dispatch RX, feature-setting, DMAC init, EMAC init, and link-rate programming through variant-specific callbacks. `ravb_ptp.c` uses `struct ravb_private`, register definitions, and PTP structures to access hardware time and interrupt state under the shared driver lock.

## Dependencies
The header depends on kernel networking, MDIO bitbang, page-pool, PHY, PTP, DMA, NAPI, reset, and time types through the C files that include it. It assumes AVB hardware register layout compatibility and uses Linux bit macros and endian types throughout descriptor definitions.

## Integration Points
`ravb_main.c` consumes nearly all register and descriptor definitions for probe, open, TX/RX, IRQ, ethtool, PM, and MDIO. `ravb_ptp.c` consumes the PTP register and private-state definitions. The netdevice and ethtool paths depend on `ravb_private` fields for stats, timestamping, WOL, PHY state, and hardware feature selection.

## Risks
Register and descriptor definitions are tightly coupled to hardware manuals; incorrect bit positions can cause silent device malfunction. `struct ravb_private` spans many subsystems, so lifetime mistakes around rings, page pools, clocks, PTP clocks, and MDIO state can cross subsystem boundaries. Capability flags in `struct ravb_hw_info` must match the exact compatible string or paths like multi-IRQ setup, gPTP, checksum, and queue count can be wrong.

## Test and Build Signals
The header is validated by building `ravb.o` with `ravb_main.o` and `ravb_ptp.o`. Strong runtime signals are successful probe for every compatible table entry, correct queue count selection, functional TX/RX descriptor handling, ethtool timestamp capability reporting, PTP registration only on capable hardware, and clean suspend/resume with no stale private-state usage.
