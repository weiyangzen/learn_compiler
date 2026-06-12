# Research: sources/linux/drivers/net/ethernet/broadcom/asp2/bcmasp.h

## Purpose

`bcmasp.h` is the shared private header for the Broadcom ASP 2.0 driver. It defines ASP core register offsets, interrupt and wake bits, RX filter layout, descriptor formats, software state structures, MMIO accessor helpers, packet-offload command formats, and cross-file function prototypes.

## Important APIs/data structures

`struct bcmasp_desc` is the 16-byte DMA descriptor used by TX and RX rings, with address bits in `buf`, descriptor status flags above bit 39, and per-descriptor `size` and `flags` fields. `struct bcmasp_tx_cb` tracks skb ownership and DMA unmap metadata for TX descriptors.

`struct bcmasp_intf` is the per-netdev state: channel/port/index, TX/RX NAPI, TX and RX descriptor rings, streaming RX data ring, page pool, mapped per-port resources, PHY metadata, message level, stats, MIB counters, and WOL settings. `struct bcmasp_priv` is the shared device state: platform device, clock, IRQs, MMIO base, interface list, filter arrays, locks, and platform variant parameters.

The header also defines `struct bcmasp_net_filter` for ethtool wake filters, `struct bcmasp_mda_filter` for MAC destination-address filters, `struct bcmasp_plat_data` for hardware variant data, and `struct bcmasp_pkt_offload` for TX checksum offload commands prepended to SKBs.

## Control flow

Implementation files use the accessor macros to read and write either per-interface register blocks or ASP core blocks. `bcmasp.c` uses shared-core definitions for interrupts, clocks, wake, and filters. `bcmasp_intf.c` uses descriptor, packet-offload, resource, NAPI, PHY, and ring definitions. `bcmasp_ethtool.c` uses stats, WOL, EEE, MIB, and filter prototypes.

The prototypes form the cross-file contract: interface creation/destruction and suspend/resume are implemented in `bcmasp_intf.c`; interrupt, filter, clock, and WOL helpers are implemented in `bcmasp.c`; `bcmasp_ethtool_ops` is implemented in `bcmasp_ethtool.c`.

## Dependencies

The header includes netdevice, phy, non-atomic 64-bit I/O helpers, ethtool UAPI, and page-pool helpers. It assumes register bit helpers such as `BIT`, `BIT_ULL`, `GENMASK`, and `GENMASK_ULL` from kernel headers. It also depends on `bcmasp_intf_defs.h` users for per-interface offsets outside this core header.

## Integration points

All ASP source files include this header. Kconfig's `PAGE_POOL`, `PHYLIB`, and OF dependencies correspond directly to types and APIs exposed here. The descriptor and offload definitions define the ABI between software and ASP hardware DMA engines.

## Risks

The header contains many hardware bit encodings; any shift or mask error affects register programming across multiple files. `bcmasp_mib_counters` must stay in the same order as `bcmasp_gstrings_stats` in `bcmasp_ethtool.c`, which is documented there but enforced only by convention. The generated I/O accessor macros make register access compact but hide address calculation, so incorrect resource mapping in `bcmasp_intf.c` can silently affect many operations.

## Test/build signals

Build signals include successful compilation of all three ASP objects and no unresolved cross-file prototypes. Runtime validation includes sane descriptor DMA behavior, correct per-port register access, ethtool stats matching MIB counter layout, wake-filter operation, WOL suspend/resume, and checksum offload functioning without corrupting packet headroom.
