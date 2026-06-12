# Research: sources/linux/drivers/nvdimm/claim.c

## Purpose

This file centralizes namespace claiming and namespace byte-I/O enablement. It attaches/detaches namespace objects to BTT/PFN/DAX personalities, handles sysfs writes to a personality's `namespace` attribute, provides a generic 4 KiB info-block checksum helper, and implements direct namespace I/O for pmem-backed namespace_io devices.

## Important APIs/Data Structures

- `__nd_attach_ndns()` and `__nd_detach_ndns()` mutate `ndns->claim` and the holder's namespace pointer under the bus reconfiguration lock.
- `nd_namespace_store()` parses a namespace sysfs write and enforces claim-class compatibility before attaching or detaching.
- `to_nd_pfn_safe()` abstracts PFN access for both `nd_pfn` and `nd_dax`, since DAX embeds an `nd_pfn`.
- `nd_sb_checksum()` computes the shared Fletcher64 checksum for BTT and PFN superblocks.
- `devm_nsio_enable()` and `devm_nsio_disable()` reserve, map, badblock-populate, and unmap namespace I/O resources.
- `nsio_rw_bytes()` performs reads and writes against mapped persistent memory and handles poison-clearing constraints.

## Control Flow

- A personality device writes a namespace name to `nd_namespace_store()`. If the target namespace is unclaimed, sufficiently large, and claim-class compatible, it is attached with a device reference.
- Writing an empty namespace string detaches the namespace and either unregisters an idle seed device or resets its configuration fields.
- BTT and PFN superblock checksum code saves the checksum field, zeros it for calculation, and restores the saved value.
- Namespace enablement requests the physical memory range, initializes badblocks, populates them from region badblocks, and maps the range as persistent memory.
- Byte reads check badblocks and use machine-check-safe copy; writes may clear poison only for aligned non-atomic writes, then flush persistent memory.

## Dependencies

- Uses NVDIMM bus locking and object declarations from `nd-core.h` and `nd.h`.
- Integrates with BTT and PFN definitions for type checks and checksum size assumptions.
- Uses namespace I/O helpers and region badblock population from namespace/region code.
- Depends on pmem mapping and flush primitives available through the broader libnvdimm environment.

## Integration Points

- `btt_devs.c`, PFN code, and `dax_devs.c` use these helpers to claim namespaces.
- `btt.c` uses `devm_namespace_enable()` before creating translated disks.
- `namespace_devs.c` exposes claim and holder-class sysfs state that drives `nd_namespace_store()`.
- `bus.c` supplies `nvdimm_clear_poison()` used by `nsio_rw_bytes()`.

## Risks

- Claim attach/detach requires the reconfiguration mutex; using the unlocked helpers outside that lock would race multiple holders.
- Reset-on-detach behavior differs by holder type, so stale UUID, sector-size, or mode state can persist if a type is mishandled.
- Poison clearing is only allowed for aligned, non-atomic writes; attempting it for metadata/atomic writes returns errors instead.
- `nsio_rw_bytes()` bounds checks against `nsio->size`, so callers must enable the namespace with the exact intended capacity.

## Test/Build Signals

- Sysfs tests should cover namespace attach, detach, wrong claim-class rejection, already-active rejection, and too-small namespace rejection.
- Checksum tests should validate both BTT and PFN 4 KiB info-block checksums.
- I/O tests should cover normal reads/writes, badblock read failures, aligned poison clear writes, atomic-write refusal on poisoned sectors, and resource cleanup through devm teardown.
