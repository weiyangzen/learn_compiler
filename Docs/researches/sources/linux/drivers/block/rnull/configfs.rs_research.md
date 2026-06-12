# Research: sources/linux/drivers/block/rnull/configfs.rs

## Purpose
This Rust module implements the configfs interface for the Rust null block driver. It defines the top-level `rnull` subsystem, lets users create per-device configuration groups, and turns configfs attributes into live `NullBlkDevice` instances.

## Important APIs/Data Structures
- `subsystem()` builds the `configfs::Subsystem<Config>` and exposes a `features` attribute that advertises supported knobs.
- `Config` implements `GroupOperations::make_group`, which creates a `DeviceConfig` child per configfs group.
- `IRQMode` encodes completion behavior with `None` and `Soft`, implements `TryFrom<u8>`, and formats back to the numeric configfs ABI.
- `DeviceConfigInner` holds mutable device state: `powered`, `name`, `block_size`, `rotational`, `capacity_mib`, `irq_mode`, and the optional live `GenDisk<NullBlkDevice>`.
- Attribute operations implement the user ABI:
  - `power` creates or destroys the live disk.
  - `blocksize`, `rotational`, `size`, and `irqmode` can only change while unpowered and validate input.

## Control Flow
The subsystem is created during module init in `rnull.rs`. When a user makes a configfs group, `make_group` allocates a `DeviceConfig` with default parameters. Reads return current configuration values. Writing `power=1` calls `NullBlkDevice::new` and stores the returned `GenDisk`; writing `power=0` drops the disk. Writes to other attributes are rejected with `EBUSY` if the device is already powered.

## Dependencies
Depends on Rust-for-Linux configfs wrappers, formatting helpers, mutexes, page-sized attribute buffers, CString handling, and the `NullBlkDevice` constructor from the parent module.

## Integration Points
This is the control plane for `rnull.rs`. The configfs subsystem created in the module root delegates all per-device lifecycle and configuration to this file.

## Risks
The design is intentionally simple, but correctness depends on the configfs ABI staying stable and on locking around `DeviceConfigInner` to serialize power transitions with attribute changes. Because powering on stores a live `GenDisk`, any future extension that adds asynchronous teardown would need much stricter lifetime management.

## Test/Build Signals
There are no explicit tests here. Build signals are trait-implementation correctness against the Rust kernel APIs. Runtime validation comes from being able to create a configfs group, set attributes, toggle `power`, and observe a block device appear/disappear.
