# Research: sources/linux/drivers/mtd/devices/mtd_intel_dg.c

## Purpose
This auxiliary driver exposes Intel discrete GPU NVM regions, provided by i915 or xe auxiliary devices, as a NOR-like MTD master with per-region partitions. It abstracts descriptor parsing, read/write/erase register access, runtime power management, and region access permissions.

## Important APIs/Data Structures
- `struct intel_dg_nvm` contains the MTD device, runtime device, MMIO bases, lock, reference count, total size, and flexible region table.
- Low-level accessors: `idg_nvm_set_region_id()`, `idg_nvm_read32()`, `idg_nvm_read64()`, `idg_nvm_write32()`, `idg_nvm_write64()`, and `idg_nvm_error()`.
- Region setup: `idg_nvm_is_valid()`, `idg_nvm_get_access_map()`, `idg_nvm_region_readable()`, `idg_nvm_region_writable()`, and `intel_dg_nvm_init()`.
- MTD callbacks: `intel_dg_mtd_read()`, `intel_dg_mtd_write()`, and `intel_dg_mtd_erase()`.
- Lifetime hooks: `_get_device`, `_put_device`, `kref`, and `intel_dg_nvm_release()`.

## Control Flow
Probe counts named regions from the auxiliary device payload, allocates a flexible `intel_dg_nvm`, enables runtime PM, maps BAR resources, validates the flash descriptor signature, reads the access map, computes region offsets/sizes from descriptor registers, then registers an MTD device with readable regions as partitions. Reads and writes locate the containing region, clamp the operation within that region, resume the device, take the region lock, perform aligned 32/64-bit MMIO-triggered access with partial-word fixups, and autosuspend. Erase validates 4 KiB alignment, splits across regions, issues 4 KiB erase commands, and optionally waits for non-posted erase completion through the second BAR.

## Dependencies
- Auxiliary bus with IDs `i915.nvm` and `xe.nvm`.
- `linux/intel_dg_nvm_aux.h` for region metadata and BAR resources.
- MMIO, runtime PM, MTD partitions, bitfield helpers, and kref/mutex infrastructure.

## Integration Points
- Consumes region definitions and flags from the graphics driver auxiliary device.
- Registers partitions named `<aux-dev>.<region-name>`.
- Masks MTD writeability for regions not writable in the firmware access map unless the provider requested `writable_override`.

## Risks
- `intel_dg_mtd_read()` and `intel_dg_mtd_write()` log `nvm->regions[idx]` before verifying that `idx < nregions`, so an out-of-range offset can access past the region array in the debug path.
- Partial word rewrite casts byte buffers to `u32 *`; unaligned source buffers rely on architecture tolerance through `memcpy()` but the cast is still fragile.
- Hardware has a documented 1 KiB crossing workaround; missing cases could trigger access errors.
- Erase/write access to firmware NVM is high impact, especially with writable override.
- Runtime PM error paths must balance `resume_and_get()` and `put_autosuspend()`.

## Test/Build Signals
- Build requires auxiliary bus support, MTD, runtime PM, and the Intel DG NVM auxiliary header.
- Probe logs invalid descriptor signatures, access-map failures, and registered region details at debug level.
- Runtime failures surface as MTD I/O errors after `NVM_ACCESS_ERROR_REG` checks or non-posted erase timeouts.
