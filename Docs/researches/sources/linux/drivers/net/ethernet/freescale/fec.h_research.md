# Research: sources/linux/drivers/net/ethernet/freescale/fec.h

## Purpose

`fec.h` is the shared private header for the main NXP/Freescale Fast Ethernet Controller driver and its PTP companion. It defines register offsets, buffer descriptor layouts, descriptor status bits, hardware quirk flags, queue structures, the main per-device private state, and the exported PTP helper prototypes used by `fec_main.c`.

## Important APIs/data structures

- Register offset macros cover generic ENET/FEC blocks and the `CONFIG_M5272` alternate ColdFire map. Helpers such as `FEC_R_DES_START(X)`, `FEC_X_DES_START(X)`, `FEC_R_BUFF_SIZE(X)`, `FEC_DMA_CFG(X)`, and `FEC_RCMR(X)` abstract queue-indexed register selection.
- `struct bufdesc` changes field order and endian conversion macros depending on ARM/ARM64 versus other architectures. `struct bufdesc_ex` adds enhanced descriptor fields (`cbd_esc`, `cbd_prot`, `cbd_bdu`, `ts`) for checksum, VLAN, AVB, and timestamp features.
- Descriptor bit macros define ownership and status for Rx and Tx (`BD_ENET_RX_EMPTY`, `BD_ENET_RX_LAST`, `BD_ENET_TX_READY`, `BD_ENET_TX_LAST`, enhanced bits such as `BD_ENET_TX_TS`, `BD_ENET_TX_PINS`, and `BD_ENET_RX_VLAN`).
- Queue sizing constants define page-pool-backed Rx rings and 1024-entry Tx rings, including XDP/AF_XDP constraints.
- `struct bufdesc_prop` is the common ring descriptor cursor with base, last, current, DMA address, active-register pointer, ring size, and descriptor stride.
- `struct fec_enet_priv_tx_q` and `struct fec_enet_priv_rx_q` hold queue-specific descriptor rings, Tx bounce buffers, SKB/XDP/XSK buffer metadata, page pool state, XDP rxq registration, and XDP stats.
- `struct fec_enet_private` is the core driver state: mapped registers, clocks, queue arrays, platform device, MDIO/phylib fields, IRQs, quirks, NAPI, work items, PTP state, stop-mode integration, power-management QoS, coalescing settings, and flexible ethtool stats storage.
- PTP API declarations (`fec_ptp_init`, `fec_ptp_start_cyclecounter`, `fec_ptp_set`, `fec_ptp_get`, etc.) are consumed by the main driver when enhanced descriptors are available.

## Control flow

The header does not run code directly, but it shapes all main-driver control flow:

- Probe populates `fec_enet_private`, quirk flags, clocks, queues, and `bufdesc_prop` rings.
- Open/start paths initialize `bufdesc` or `bufdesc_ex` rings and write register offsets from this header.
- Tx/Rx paths use descriptor status bits to transfer ownership between CPU and hardware.
- PTP and hardware timestamp paths rely on enhanced descriptor fields and the PTP state members in `fec_enet_private`.
- Ettool, MDIO, power management, and XDP paths all use fields stored in `fec_enet_private`.

## Dependencies

- Includes Linux networking, BPF/XDP, timestamping, PTP clock, timecounter, PM QoS, and i.MX firmware headers.
- Depends on architecture config for descriptor byte order and field order.
- Depends on kernel config and SoC-specific quirks for register availability and feature enabling.

## Integration points

- Directly integrated by `fec_main.c` and `fec_ptp.c`.
- Exposes public-like internal contracts for FEC queue layout, descriptor ownership, hardware features, timestamping, and driver state.
- Connects the driver to netdev, phylib/MDIO, page pool, XDP, AF_XDP, PTP clock, PM runtime, and i.MX stop-mode/SCU mechanisms through stored state and declarations.

## Risks

- Descriptor layout is architecture-sensitive. Any mismatch in endian conversion or field order will corrupt DMA descriptors.
- Quirk bits are behavioral gates used throughout the driver; a wrong quirk assignment can select unsupported registers, disable workarounds, or expose features that hardware lacks.
- Ring size constants are assumed to be powers of two in several paths; changing them can break index arithmetic and wrap behavior.
- `struct fec_enet_private` ends with flexible `ethtool_stats[]`; allocations must include `FEC_STATS_SIZE` where stats are enabled.
- PTP state shares clocks and reset-sensitive hardware registers with the main MAC path, so locking fields (`ptp_clk_mutex`, `tmreg_lock`) are part of the correctness contract.

## Test/build signals

- Build signals include architecture-specific compilation for ARM/ARM64 and ColdFire/M5272 paths.
- Runtime sanity is visible through successful netdev registration, Tx/Rx descriptor progress, ethtool stats, timestamp support in `get_ts_info`, and absence of DMA mapping or descriptor timeout errors.
- Compiler warnings around descriptor size/log2 assumptions (`WARN_ON(dsize != (1 << dsize_log2))` in users) indicate layout problems.
