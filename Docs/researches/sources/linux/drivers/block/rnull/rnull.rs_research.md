# Research: sources/linux/drivers/block/rnull/rnull.rs

## Purpose
This file is the Rust null block driver’s module root and request-path implementation. It registers the configfs subsystem used to provision devices and defines a minimal blk-mq device that immediately completes all requests.

## Important APIs/Data Structures
- `module!` declares the kernel module as `rnull_mod`.
- `NullBlkModule` owns a pinned `configfs_subsystem`, created at module init by `configfs::subsystem()`.
- `NullBlkDevice::new` allocates a one-queue `TagSet`, stores `QueueData`, and uses `GenDiskBuilder` to construct the block device with configurable capacity, block size, rotational flag, and name.
- `QueueData` currently carries only `irq_mode`.
- `impl Operations for NullBlkDevice` defines request handling:
  - `queue_rq` either ends requests inline (`IRQMode::None`) or marks them for deferred completion (`IRQMode::Soft`).
  - `complete` finishes deferred requests.
  - `commit_rqs` is a no-op.

## Control Flow
On module load, `NullBlkModule::init` logs startup and installs the configfs subsystem. Users then create configured devices through the configfs code in `configfs.rs`. Once a `GenDisk` exists, block-layer requests enter `queue_rq` and are completed successfully without touching storage.

## Dependencies
Depends on Rust-for-Linux block abstractions, blk-mq `Operations`, `GenDisk`/`TagSet`, configfs support, and kernel allocation/synchronization wrappers. It imports `IRQMode` from `configfs.rs`.

## Integration Points
`configfs.rs` is the sole control plane and constructs devices via `NullBlkDevice::new`. The module as a whole is enabled by the adjacent Kconfig and Makefile entries.

## Risks
The request path intentionally does almost nothing, so the main risks are semantic rather than algorithmic: capacity and block-size settings must match the configfs contract, and the assumption that `end_ok` cannot fail depends on request ownership remaining unique at completion time.

## Test/Build Signals
There are no tests in this subset. Strong signals include module load success, configfs registration, and the ability to issue read/write requests that complete immediately under both IRQ modes.
