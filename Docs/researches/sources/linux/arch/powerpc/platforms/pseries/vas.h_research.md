# Research: sources/linux/arch/powerpc/platforms/pseries/vas.h

## Purpose
Defines the pSeries-private VAS flags, capability descriptors, migration enums, and per-window/per-feature state containers used by `vas.c` and related sysfs code.

## Important APIs/Data Structures
Key constants are window modify flags (`VAS_MOD_WIN_*`), window status values (`VAS_WIN_*`), user-mode capability bits, and capability descriptors for GZIP default/QoS. `enum vas_migrate_action` and `enum vas_cop_feat_type` name migration transitions and feature slots. `struct hv_vas_cop_feat_caps` and `struct hv_vas_win_lpar` model hypervisor-returned packed buffers. `struct vas_cop_feat_caps`, `struct vas_caps`, and `struct pseries_vas_window` are the native kernel tracking structures. Declared integration helpers are `sysfs_add_vas_caps()`, `vas_reconfig_capabilties()`, `sysfs_pseries_vas_init()`, `vas_migration_handler()`, and `pseries_vas_dlpar_cpu()`.

## Control Flow
This header does not execute logic, but it shapes the lifecycle in `vas.c`: capability queries populate `hv_vas_cop_feat_caps`, open windows live in `vas_caps.list`, and migration/DLPAR paths flip `pseries_vas_window` status bits. The conditional inline stubs ensure callers can compile even when `CONFIG_PPC_VAS` is disabled.

## Dependencies
Depends on generic `asm/vas.h` definitions, atomic/list primitives embedded in the declared structs, and Linux mutex/stringify headers. The layout/alignment directives match HV buffer expectations.

## Integration Points
Shared by the pSeries VAS implementation and any local sysfs or platform code that needs capability or window structure knowledge. The conditional prototypes are the interface boundary for migration and CPU hotplug callers outside this directory.

## Risks
Packed HV structures are ABI-sensitive; field order, endianness, or alignment changes would break HCALL data exchange. Status-bit meanings are relied on by migration and DLPAR logic, so changing them without auditing close/reopen code would create latent state corruption.

## Test/Build Signals
Build success requires the struct layouts and prototypes to satisfy `vas.c` and any sysfs companion code. Runtime validation comes indirectly from successful capability parsing, correct sysfs values, and migration/DLPAR behavior matching the encoded status flags.
