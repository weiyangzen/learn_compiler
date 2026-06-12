# Research: sources/linux/drivers/misc/ocxl/sysfs.c

## Purpose
Creates OCXL AFU sysfs attributes and a binary global-MMIO attribute for userspace inspection and mapping.

## Important APIs/Data Structures
Local device attributes expose `global_mmio_size`, `pp_mmio_size`, `afu_version`, `contexts`, and `reload_on_reset`. The binary attribute `global_mmio_area` supports `.read` and `.mmap`. Public internal APIs are `ocxl_sysfs_register_afu()` and `ocxl_sysfs_unregister_afu()`.

## Control Flow
Registration creates scalar device files, initializes the binary attribute, and creates it with size from AFU configuration. Reads copy from `afu->global_mmio_ptr`; mmap validates page range, marks the VMA as I/O/PFN-mapped/noncached, and inserts PFNs on fault. Unregistration removes scalar and binary files.

## Dependencies
Depends on sysfs, kobjects/devices, VMA fault handling, `memcpy_fromio()`, `vmf_insert_pfn()`, and OCXL config reset/reload helpers.

## Integration Points
Called by the AFU file registration layer. The reset/reload attribute reaches back to the parent PCI device through `struct ocxl_fn`.

## Risks
`global_mmio_read()` does not clamp `count` to the end of the MMIO window after validating `off`, so callers relying on sysfs core clamping should be checked carefully. Mapping exposes device registers to userspace and depends on AFU size/start values being correct.

## Test/Build Signals
Runtime tests should verify sysfs file creation/removal, reset-reload parsing, short and boundary binary reads, mmap SIGBUS past the MMIO range, and noncached PFN mappings.
