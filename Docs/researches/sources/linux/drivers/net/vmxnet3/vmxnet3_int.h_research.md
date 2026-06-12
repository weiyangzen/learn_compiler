# Research: sources/linux/drivers/net/vmxnet3/vmxnet3_int.h

## Purpose
`vmxnet3_int.h` is the internal contract shared by the vmxnet3 core driver, ethtool support, and XDP support. It collects Linux dependencies, driver versioning, capability and revision constants, ring helpers, queue and adapter state structures, BAR access macros, sizing defaults, version predicates, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct vmxnet3_cmd_ring` and `struct vmxnet3_comp_ring` model producer/consumer descriptor rings with indices, generation bits, size, and DMA address.
- Inline helpers `vmxnet3_cmd_ring_adv_next2fill()`, `vmxnet3_cmd_ring_adv_next2comp()`, `vmxnet3_cmd_ring_desc_avail()`, and `vmxnet3_comp_ring_adv_next2proc()` encapsulate ring-index movement.
- `struct vmxnet3_tx_queue` contains TX command/data/timestamp/completion rings, buffer metadata, queue control pointer, lock, stats, and queue identity.
- `struct vmxnet3_rx_queue` contains RX command rings, data/timestamp/completion rings, NAPI, buffer metadata, page pool, XDP RX queue info, stats, and queue identity.
- `struct vmxnet3_adapter` is the top-level per-device state: queues, BAR mappings, PCI/netdev pointers, coherent shared blocks, RSS/coalescing/PM config, capabilities, ring sizes, interrupt config, XDP program pointer, work item, state bits, and offload settings.
- Macros define max/default queue counts, ring sizes, data-ring sizes, RSS table size, interrupt vector limits, MTU-relevant sizes, BAR accessors, revision checks, and shared capability bits.
- Prototypes expose core lifecycle, feature, stats, queue, ethtool, page-pool, and capability helpers to companion source files.

## Control Flow
The header has no standalone runtime control flow, but its inline ring helpers are executed in TX/RX hot paths. `next2fill`, `next2comp`, and `next2proc` wrap at ring size boundaries and flip generation bits so software and hardware can distinguish new descriptors from old ones. Version predicate macros gate behavior in all vmxnet3 source files.

## Dependencies
- Linux kernel networking, PCI, DMA, SKB, VLAN, BPF, page-pool, XDP, interrupt, workqueue, and synchronization headers.
- Architecture DMA/page/checksum headers.
- vmxnet3 hardware descriptor and register definitions from `vmxnet3_defs.h`.

## Integration Points
- Included by `vmxnet3_drv.c`, `vmxnet3_ethtool.c`, `vmxnet3_xdp.c`, and `vmxnet3_xdp.h`.
- Defines the layout used by `netdev_priv()` for vmxnet3 devices and by ethtool offset-based stats reporting.
- Holds the RCU `xdp_bpf_prog` pointer consumed by XDP receive and feature paths.
- Provides BAR access macros used for all vmxnet3 register commands and interrupt masks.
- Exposes exported symbols such as `vmxnet3_set_ethtool_ops()`, `vmxnet3_get_stats64()`, `vmxnet3_create_queues()`, and lifecycle helpers across compilation units.

## Risks
- Queue and adapter structure layout is shared across core, ethtool, and XDP code; changing fields can break offset-based stats or assumptions in hot paths.
- Ring helper semantics are subtle: generation-bit changes and one-empty-descriptor accounting are part of the hardware ABI.
- Capability and version macros gate hardware behavior; incorrect revision comparisons can enable unsupported descriptor formats or offloads.
- `struct vmxnet3_adapter` contains many resources with different lifetimes; adding fields requires matching probe/open/close/remove cleanup.
- Several limits must stay consistent with vmxnet3 hardware definitions, UPT RSS limits, and Linux networking constraints.

## Test/Build Signals
- Any change to this header should compile all vmxnet3 objects together because it affects every source file in the driver.
- Build errors often reveal missing prototypes or stale field names, while runtime failures may appear as queue hangs, descriptor errors, or incorrect ethtool stats.
- Useful validation includes TX/RX traffic, RSS, XDP, ring resize, feature toggles, and suspend/resume because each uses different portions of the shared structures.
