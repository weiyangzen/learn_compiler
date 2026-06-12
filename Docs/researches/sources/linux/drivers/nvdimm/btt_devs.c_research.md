# Research: sources/linux/drivers/nvdimm/btt_devs.c

## Purpose

This file implements the libnvdimm BTT personality device. It creates `nd_btt` devices, exposes their sysfs configuration, attaches namespaces, validates BTT arena superblocks, and probes existing BTT metadata from a namespace claim.

## Important APIs/Data Structures

- `struct nd_btt` carries the BTT device object, claimed namespace, runtime `struct btt`, selected sector size, size, UUID, ID, version, and initial metadata offset.
- Sysfs attributes include `sector_size`, `uuid`, `namespace`, `size`, and `log_zero_flags`.
- `__nd_btt_create()` allocates and initializes a BTT seed or probed device.
- `nd_btt_arena_is_valid()` validates BTT signature, parent namespace UUID, checksum, and error-flag reporting.
- `nd_btt_version()` chooses BTT v1.1 vs v2.0 semantics and validates version-specific superblock location.
- `nd_btt_probe()` probes a namespace and registers an `nd_btt` if the namespace claim class permits BTT.

## Control Flow

- Seed creation calls `nd_btt_create()`, which allocates an unconfigured `btt<region>.<id>` device and registers it asynchronously.
- Userspace configures the seed through sysfs: choose sector size, set UUID, and write a namespace name, all while the device is disabled and under the NVDIMM bus lock.
- Probe path creates a BTT device already attached to the namespace, allocates a temporary superblock, validates version and metadata, imports the external LBA size and BTT UUID, then registers the device.
- Release detaches the namespace, frees the region BTT ID, UUID, and `nd_btt` allocation.

## Dependencies

- Uses claim helpers from `claim.c` for `nd_namespace_store()`, `__nd_attach_ndns()`, and `nd_detach_ndns()`.
- Uses BTT structures and validation contracts from `btt.h`.
- Uses shared sysfs helpers from `core.c` for UUID parsing and size selection.
- Uses namespace capacity and UUID helpers from `namespace_devs.c`.

## Integration Points

- `btt.c` consumes configured `nd_btt` devices through `nvdimm_namespace_attach_btt()`.
- `namespace_devs.c` determines whether a namespace's holder class should be BTT v1.1 or BTT2.0 and exposes holder state to userspace.
- The NVDIMM bus matches this device as `ND_DEVICE_BTT` through its modalias/type support.

## Risks

- Version detection is offset-sensitive: BTT v1.1 expects metadata at 4 KiB, while BTT2.0 starts at offset 0.
- `nd_btt_arena_is_valid()` temporarily clears the checksum field before recalculation; callers must not depend on the transient field value.
- Namespace attachment must be serialized with the reconfiguration mutex, or multiple personalities can claim the same namespace.
- A valid error flag in the arena superblock is only logged here; later I/O code must enforce any required read-only or error behavior.

## Test/Build Signals

- Sysfs tests should verify accepted BTT sector sizes: `512`, metadata sizes such as `520`, and `4096` variants.
- Probe tests should cover `NVDIMM_CCLASS_NONE`, `BTT`, `BTT2`, and `force_raw`.
- Metadata tests need valid/invalid signature, parent UUID, checksum, and version combinations.
- Successful attach is visible as a registered `nd_btt` device and later as a BTT-backed disk from `btt.c`.
