# Research: sources/linux/drivers/net/ethernet/airoha/airoha_ppe.c

## Purpose
`airoha_ppe.c` implements Packet Processing Engine flow offload support for the Airoha Ethernet driver. It translates tc flower flow rules into FOE hardware entries, allocates and manages FOE tables, coordinates with the NPU for firmware-side PPE setup and stats, tracks flow lifetime, and exports a PPE device handle for other drivers.

## Important APIs and Data Structures
Two rhashtable parameter sets define lookups by flow cookie and by bridge MAC tuple. `flow_offload_mutex` serializes high-level flow offload and NPU setup, while `ppe_lock` protects FOE table access, per-hash lists, and L2 subflow mutation.

Important public entry points are `airoha_ppe_init()`, `airoha_ppe_deinit()`, `airoha_ppe_setup_tc_block_cb()`, `airoha_ppe_check_skb()`, `airoha_ppe_init_upd_mem()`, `airoha_ppe_get_dev()`, `airoha_ppe_put_dev()`, `airoha_ppe_get_total_num_entries()`, `airoha_ppe_foe_get_entry()`, and `airoha_ppe_foe_entry_get_stats()`.

Hardware entries use `struct airoha_foe_entry` and `struct airoha_flow_table_entry` from `airoha_eth.h`. Runtime flow data is staged in `struct airoha_flow_data`; destination-device acceleration information is captured in `struct airoha_wdma_info`.

## Control Flow
Initialization allocates `struct airoha_ppe`, assigns `setup_tc_block_cb` and `check_skb` operation hooks, allocates coherent FOE memory sized as total SRAM plus DRAM entries, allocates per-hash software flow lists, optionally allocates coherent stats memory, initializes rate-limiting check timestamps, flushes SRAM entries, creates flow and L2 rhashtables, and initializes debugfs.

NPU/PPE setup is lazy. `airoha_ppe_setup_tc_block_cb()` rejects offload until all netdevices are registered, then under `flow_offload_mutex` calls `airoha_ppe_offload_setup()` if `eth->npu` is absent. That routine obtains or auto-loads `airoha-npu`, sends NPU PPE init, waits until firmware writes PPE flow configuration registers, sets up stats memory when supported, programs PPE hardware registers, resets stats, and publishes the NPU pointer with RCU.

Flow replace validates supported flower keys, classifies L2 bridge, IPv4 HNAPT, or IPv6 5-tuple offload, applies supported actions, prepares an FOE entry, fills tuples, installs software tracking, and inserts the cookie into the root flow table. Flow destroy removes the FOE/L2 software entry and invalidates a committed hardware slot if present. Flow stats refreshes idle time from hardware and accumulates packet/byte deltas from NPU stats.

FOE commit flow computes a hardware hash from entry fields, stores entries in per-hash software lists until the hardware reports an unbound entry through `airoha_ppe_check_skb()`, compares the unbound hardware entry to pending software entries, commits a matching bound entry, and records the hardware hash. SRAM entries are read and written through `REG_PPE_RAM_CTRL` and `REG_PPE_RAM_ENTRY`; DRAM entries are directly backed by coherent memory.

## Dependencies
The file depends on tc flower flow-dissector/action APIs, rhashtable, DSA helpers, netdevice path forwarding for WDMA paths, platform/OF device lookup, RCU, coherent DMA allocation, debugfs initialization, and the FE/PPE register map in `airoha_regs.h`. It also depends on NPU symbols and the public Airoha offload device contract.

## Integration Points
The tc block integration point is the `airoha_ppe_dev.ops.setup_tc_block_cb` callback. Packet receive paths call `check_skb` with a FOE hash so pending software rules can bind when hardware creates an unbound entry. DSA integration maps switch ports to conduit devices and NBQ values. WDMA integration uses `dev_fill_forward_path()` and `DEV_PATH_MTK_WDMA` metadata. NPU integration provides PPE firmware init, stats setup, and lifecycle ownership.

## Risks
The FOE hash and comparison logic must match hardware exactly; otherwise flows may never bind or may bind to the wrong unbound entry. L2 flows create subflows from existing hardware entries and require careful cleanup under `ppe_lock`. Stats index mapping subtracts `PPE_STATS_NUM_ENTRIES` for entries beyond the stats region, which is hardware-specific and easy to mis-size. Several offload features are intentionally unsupported and return `-EOPNOTSUPP`, so tc rule coverage is narrow. `airoha_ppe_check_skb()` throttles per hash with a 16-bit jiffies timestamp; wraparound is expected but timing behavior should be understood.

## Test and Build Signals
Build signals include successful compilation with tc, DSA, rhashtable, and Airoha offload APIs enabled or disabled. Runtime signals include successful PPE debugfs creation, no errors from SRAM flush, lazy NPU setup on first tc offload, tc flower replace/destroy/stats behavior, FOE entries appearing in debugfs, correct RCU cleanup on deinit, and packet/byte stats incrementing when `CONFIG_NET_AIROHA_FLOW_STATS` is enabled on a supported SoC.
