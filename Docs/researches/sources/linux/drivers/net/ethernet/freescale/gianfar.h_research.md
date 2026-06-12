# Research: sources/linux/drivers/net/ethernet/freescale/gianfar.h

## Purpose

`gianfar.h` is the shared hardware contract for the Gianfar/eTSEC driver. It defines register bit masks, descriptor formats, register layout, queue/group/private state structures, filer table formats, feature flags, errata identifiers, and inline register helpers used by `gianfar.c` and `gianfar_ethtool.c`.

The header is not a passive collection of constants: it encodes assumptions that the C files rely on for descriptor ring size, DMA ordering, hardware-endian I/O, interrupt masks, Rx parser/filer semantics, queue grouping, and ethtool-visible statistics.

## Important APIs/Data Structures

- Descriptor structs:
  - `struct txbd8` and `struct rxbd8` model 8-byte Tx/Rx buffer descriptors with combined `lstatus` access and split status/length fields.
  - `struct txfcb` and `struct rxfcb` model hardware frame control blocks used for checksum offload, VLAN insertion/extraction, queue index reporting, and timestamp support.
  - `struct gianfar_skb_cb` stores bytes-on-wire for BQL accounting in `skb->cb`.
- Statistics structs:
  - `struct rmon_mib` maps hardware RMON counters.
  - `struct rmon_overflow` tracks carry/overflow state for RMON receive-drop accounting.
  - `struct gfar_extra_stats` provides atomic software counters for Rx/Tx errors not fully represented by normal netdev stats.
- Register layout:
  - `struct gfar` maps the memory-mapped controller register block, including interrupt registers, DMA controls, Tx/Rx base pointers, queue controls, MAC config, filer registers, exact-match/hash tables, RMON counters, stashing attributes, interrupt steering registers, and per-ring coalescing registers.
- Queue/group/private state:
  - `struct gfar_priv_tx_q`, `struct gfar_priv_rx_q`, `struct gfar_priv_grp`, and `struct gfar_private` define the software state owned by the core driver.
  - `struct ethtool_flow_spec_container`, `struct ethtool_rx_list`, `struct gfar_filer_entry`, and `struct filer_table` support ethtool Rx classifier and filer programming.
- Inline APIs:
  - `gfar_read()` and `gfar_write()` perform big-endian MMIO access.
  - `gfar_write_filer()` and `gfar_read_filer()` program or inspect the receive queue filer table.
  - `gfar_write_isrg()` emits interrupt steering group settings.
  - `gfar_is_dma_stopped()` and `gfar_is_rx_dma_stopped()` inspect graceful stop event bits.
  - `gfar_wmb()` provides descriptor/FCB write ordering, using `eieio()` on PowerPC and `wmb()` elsewhere.
  - `gfar_clear_txbd_status()`, `gfar_rxbd_unused()`, and `gfar_rxbd_dma_lastfree()` implement ring bookkeeping helpers.
- Externally shared functions:
  - `startup_gfar()`, `stop_gfar()`, `gfar_mac_reset()`, `gfar_set_features()`, and `gfar_ethtool_ops`.

## Control Flow

This header shapes flow rather than executing the top-level lifecycle itself. The driver uses its definitions in a few major paths:

1. Hardware initialization uses `struct gfar` offsets and `MACCFG*`, `RCTRL*`, `TCTRL*`, `DMACTRL*`, `ATTR*`, and queue-enable macros to reset and configure MAC, DMA, queues, stashing, hashes, and flow control.
2. Interrupt handling uses `IEVENT_*`, `IMASK_*`, and group queue masks to decide which events to acknowledge, mask, schedule through NAPI, or treat as errors.
3. Tx and Rx paths fill `txbd8`/`rxbd8` descriptors using `TXBD_*`, `RXBD_*`, `BD_LFLAG()`, and `BD_LENGTH_MASK`, with `gfar_wmb()` enforcing the ordering expected by hardware.
4. Queue grouping uses `MAX_TX_QS`, `MAX_RX_QS`, `MAXGROUPS`, `DEFAULT_MAPPING`, `ISRG_RR0`, and `ISRG_TR0` to map queue bits to interrupt groups.
5. Ettool and core driver paths share `gfar_private` fields for coalescing, ring sizes, Rx classifier lists, WOL flags, feature flags, and filer-table shadow arrays.
6. Classifier/hash/WoL filer programming uses `RQFCR_*`, `RQFPR_*`, mask constants, `MAX_FILER_IDX`, `MAX_FILER_CACHE_IDX`, and `filer_table` to construct hardware rule entries.

## Dependencies

- Kernel networking types: `net_device`, `napi_struct`, `sk_buff`, `netdev_features_t`, `phy_interface_t`, and ethtool flow structures.
- Kernel synchronization and memory primitives: `spinlock_t`, `mutex`, `atomic64_t`, `work_struct`, barriers, and bit operations.
- Kernel DMA and MMIO primitives: `dma_addr_t`, `__iomem`, `ioread32be()`, `iowrite32be()`, and `lower_32_bits()`.
- Linux endian annotations and conversion patterns: descriptor and FCB fields are explicitly big-endian where hardware-visible.
- Optional architecture dependency: `gfar_wmb()` has a PowerPC-specific path because this hardware is PowerPC-oriented and the descriptor ordering requirements are weaker than a full cacheable/uncacheable synchronization barrier.

## Integration Points

- `gianfar.c` consumes nearly every hardware macro and all core state structures for probe, open/close, DMA ring management, interrupts, Rx/Tx offload, link adjustment, reset, and PM.
- `gianfar_ethtool.c` consumes statistics lengths, coalescing conversion helpers/macros, feature flags, private state, register dump layout, ring limits, filer constants, and shared lifecycle functions.
- The Linux ethtool API sees `GFAR_STATS_LEN`, `GFAR_EXTRA_STATS_LEN`, `struct filer_table`, and `gfar_ethtool_ops` indirectly through driver callbacks.
- The platform device path relies on `DRV_NAME`, feature flags, queue maxima, interrupt name length, and mode constants to allocate and advertise device capabilities.
- Hardware register dumps rely on `sizeof(struct gfar)` matching the intended MMIO space shape.

## Risks

- Register layout drift is high impact. `struct gfar` is used for direct MMIO offsets and ethtool register dumps; inserting, deleting, or resizing fields would silently redirect hardware access.
- Descriptor structs and endian annotations must match hardware exactly. Misinterpreting `lstatus`, `status`, or `length` changes Tx/Rx ownership and DMA lengths.
- Ring size assumptions are embedded in `TX_RING_MOD_MASK(size)` and `RX_RING_MOD_MASK(size)` as `size - 1`; callers must enforce power-of-two sizes.
- Interrupt masks combine event classes and RMON overflow mask bits. New masks need careful interaction with NAPI masking/unmasking and error accounting.
- Filer constants express hardware parser IDs and mask widths. Incorrect masks can turn a precise classifier into a broad accept/drop rule.
- `gfar_write_filer()` always programs group 0 registers. Code assuming per-group filer tables would need a structural change.
- `gfar_rxbd_dma_lastfree()` uses `lower_32_bits(rx_bd_dma_base)` and pointer deltas. Hardware or DMA configurations needing high address bits would require additional handling beyond this helper.
- `gfar_wmb()` is intentionally weaker on PowerPC. Replacing it casually with another barrier or removing it can break descriptor visibility timing.

## Test/Build Signals

- Build warnings in users of this header are especially meaningful for `__iomem`, endian mismatches, type width mismatches, and struct offset assumptions.
- Ettool register dump length should remain `sizeof(struct gfar)` and should not change unexpectedly unless the register map is intentionally updated.
- Runtime validation should include descriptor wrap behavior, power-of-two ring resizing, filer rule insertion/deletion, coalescing programming, interrupt steering on multi-group devices, and RMON stats export.
- Static review should check that every new private-state field is initialized in probe/open paths and cleaned in close/remove paths.
- Hardware tests should include both single-queue/single-group and multi-queue/multi-group modes because shared macros and structures support both.
