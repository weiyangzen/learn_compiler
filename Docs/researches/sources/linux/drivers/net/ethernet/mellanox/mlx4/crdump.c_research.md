# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/crdump.c

## Purpose
This file captures mlx4 firmware crash/debug snapshots into devlink regions. It collects PCI CR space and the firmware health buffer when catastrophic error handling asks for a dump.

## Important APIs/Data Structures
Public APIs are `mlx4_crdump_collect()`, `mlx4_crdump_init()`, and `mlx4_crdump_end()`. It defines devlink region ops for `"cr-space"` and `"fw-health"`, uses `struct mlx4_fw_crdump` from persistent device state, and tracks whether a CR access enable bit was originally set.

## Control Flow
Initialization creates two devlink regions with bounded snapshot storage. Collection first checks firmware health-buffer support and `snapshot_enable`, maps PCI BAR0 CR space, obtains a devlink snapshot ID, enables CR-space access by adjusting firmware filter and volatile-access blocking, copies CR space and health buffer into allocated memory, publishes snapshots, releases the snapshot ID, restores CR-space access state, and unmaps the BAR. End destroys both regions.

## Dependencies
The file depends on devlink region APIs, PCI BAR resource helpers, MMIO read/write, kvmalloc/kvfree, and mlx4 logging/device structures from `mlx4.h`.

## Integration Points
`catas.c` invokes `mlx4_crdump_collect()` before master reset. Devlink users can inspect the created `cr-space` and `fw-health` regions if snapshots are enabled.

## Risks
`crdump_enbale_bit_set` is a static global, so concurrent collection across devices would share state. Region create failures are logged but stored pointers may be error values unless the surrounding structure normalizes them elsewhere. Snapshot collection reads the entire BAR0 CR resource in 4-byte increments, which can be expensive and depends on safe CR access gating.

## Test/Build Signals
Build requires devlink region APIs and persistent crdump fields. Runtime signals include region creation, snapshot ID allocation, successful BAR mapping, snapshot creation logs, skip logs when health buffers or snapshots are disabled, and no leaked snapshot IDs or mappings on error paths.
