# Research: sources/linux/drivers/net/ethernet/cadence/macb.h

## Purpose

`macb.h` is the shared hardware and driver contract for the Cadence MACB/GEM Ethernet implementation. It defines register offsets, bitfield encoders, DMA descriptor layouts, statistics metadata, private driver state, queue state, platform data, PTP hooks, and helper predicates used by both the core platform driver and optional PCI/PTP support files.

## Important APIs/Data Structures

- Register constants cover legacy MACB offsets, GEM offsets, queue-specific register windows, PTP timer registers, flow screener registers, PCS/USX registers, ENST/TAPRIO registers, and WoL registers.
- Bitfield macros such as `MACB_BIT`, `MACB_BF`, `MACB_BFEXT`, `MACB_BFINS`, and their `GEM_*` variants centralize register packing and extraction.
- `struct macb_dma_desc`, `struct macb_dma_desc_64`, and `struct macb_dma_desc_ptp` model the base, 64-bit-address, and timestamp descriptor extensions. Descriptor control bits define RX ownership, SOF/EOF, checksum state, TX used/wrap/last, LSO metadata, and PTP validity.
- `struct macb_tx_skb` tracks skb, DMA mapping, size, and mapping type for TX completion cleanup.
- `struct macb_queue` holds per-queue IRQ, register offsets, TX/RX rings, DMA addresses, NAPI instances, queue stats, and TX error work.
- `struct macb` is the main private state: MMIO accessors, rings, clocks, netdev, phylink objects, capabilities, DMA configuration, PTP clock state, flow filter lists, EEE/LPI state, PM save data, and USRIO config.
- `struct macb_or_gem_ops` abstracts MACB-vs-GEM allocation, ring initialization, and RX routines.
- `struct macb_ptp_info` provides the PTP integration vtable used by `macb_main.c`.
- `struct macb_config` and `struct macb_usrio_config` represent per-compatible integration data from `macb_main.c`.
- `struct macb_platform_data` passes fixed clocks from the PCI wrapper into the platform driver.
- `struct macb_queue_enst_config` carries per-queue Enhanced Scheduled Traffic timing derived from TAPRIO offload.

## Control Flow

This header does not run control flow itself, but it shapes runtime decisions. Capability bits in `struct macb.caps` select GEM vs MACB behavior, DMA descriptor size, 64-bit DMA, PTP descriptor extension, queue disable support, jumbo frames, EEE, PCS, high-speed modes, QBV/TAPRIO, and SoC-specific USRIO handling. Inline helpers such as `macb_is_gem`, `gem_has_ptp`, `macb_dma64`, and `macb_dma_ptp` are used throughout `macb_main.c` and `macb_ptp.c` to choose register programming and descriptor layout. Under `CONFIG_MACB_USE_HWSTAMP`, real PTP function prototypes and timestamp dispatch helpers are exposed; otherwise the dispatch helpers compile to no-ops.

## Dependencies

The header includes Linux clock, phylink, PTP clock, timestamping, interrupt, PHY, and workqueue interfaces. Its types depend on netdev, NAPI, DMA, ethtool, and platform-driver concepts included indirectly by users. The PTP-related fields and helpers depend on `CONFIG_MACB_USE_HWSTAMP` and `CONFIG_ARCH_DMA_ADDR_T_64BIT` checks.

## Integration Points

`macb_main.c` consumes nearly every structure and macro in this header for probe, ring allocation, netdev operations, interrupts, phylink, ethtool, runtime PM, and SoC matching. `macb_ptp.c` uses descriptor extension helpers, TSU constants, and the `struct macb` PTP fields. `macb_pci.c` uses `struct macb_platform_data` to hand fixed-rate clocks to the platform driver. The Kbuild split relies on the inline no-op PTP helpers to keep non-hardware-timestamp builds linkable.

## Risks

Register and descriptor definitions are hardware ABI, so bitfield mistakes can corrupt DMA, link setup, PTP timestamps, or wake events. Descriptor size depends on both 64-bit DMA and PTP capability; a mismatch between `macb_dma_desc_get_size()` users and the layout helpers can break ring indexing. `struct macb` is broad and shared across interrupt, NAPI, PM, phylink, and ethtool contexts, so fields require correct locking discipline. Conditional PTP definitions must remain aligned with `macb_ptp.c` exports.

## Test/Build Signals

Header correctness is primarily signaled by successful builds across feature combinations: GEM vs MACB platforms, `CONFIG_MACB_USE_HWSTAMP` on/off, and 32-bit vs 64-bit DMA-address architectures. Runtime signals include correct ring descriptor ownership, valid phylink negotiation, ethtool statistics, hardware timestamp availability only on capable GEM instances, successful WoL programming, and TAPRIO offload acceptance only when `MACB_CAPS_QBV` is present.
