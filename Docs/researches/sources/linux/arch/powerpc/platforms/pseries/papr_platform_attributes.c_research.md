# Research: sources/linux/arch/powerpc/platforms/pseries/papr_platform_attributes.c

## Purpose
This driver publishes hypervisor-reported platform energy-scale attributes under `/sys/firmware/papr/energy_scale_info`. It converts the `H_GET_ENERGY_SCALE_INFO` hypercall data model into one sysfs directory per attribute ID with human-readable description and value files.

## Important APIs/Data Structures
- `struct energy_scale_attribute` and `struct h_energy_scale_info_hdr`: packed hypervisor response layout.
- `papr_get_attr()`: fetches one attribute on demand with `ESI_FLAGS_SINGLE`, including buffer growth on partial responses.
- `struct papr_attr` and `struct papr_group`: in-memory wrappers for sysfs attribute groups.
- `desc_show()`, `val_show()`, and `val_desc_show()`: per-file sysfs callbacks that refetch live firmware state each read.

## Control Flow
`papr_init()` runs as a pseries device initcall, checks `FW_FEATURE_LPAR` and `FW_FEATURE_ENERGY_SCALE_INFO`, allocates a buffer, and fetches all attributes with `H_GET_ENERGY_SCALE_INFO`. It validates the header offsets, creates `/sys/firmware/papr` and `energy_scale_info`, preallocates one `papr_group` per returned attribute ID, and registers sysfs groups. Individual sysfs reads later call `papr_get_attr()` again so values reflect current firmware state rather than boot-time snapshots.

## Dependencies
The code depends on pseries firmware feature flags, `plpar_hcall_norets()`, sysfs/kobject helpers, and the firmware root kobject. It includes `pseries.h` only for platform-context declarations rather than deep data sharing.

## Integration Points
Its output is entirely sysfs-facing and intended for user-space policy agents or diagnostics. It also consumes pseries feature discovery done by the broader platform setup path, because registration is conditional on firmware flags already being established.

## Risks
The buffer-resize arithmetic around partial hypercall responses is easy to misread and should be treated carefully in future edits. Failure cleanup is incomplete in one case: a `krealloc()` failure in `papr_init()` returns `-ENOMEM` without freeing the old buffer. Because each sysfs read reissues a hypercall, frequent polling can create nontrivial firmware traffic.

## Test/Build Signals
The strongest build signal is the pseries initcall plus direct use of firmware feature bits. Runtime diagnostics are `pr_warn()` lines for failed hcalls or sysfs group creation. There are no dedicated tests here; validation is successful sysfs population and sensible values on a platform advertising `FW_FEATURE_ENERGY_SCALE_INFO`.
