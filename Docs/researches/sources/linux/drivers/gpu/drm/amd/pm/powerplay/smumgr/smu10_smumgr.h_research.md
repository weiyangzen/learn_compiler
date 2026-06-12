# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu10_smumgr.h

## Purpose

This header defines the private SMU10 backend table-management structures used by `smu10_smumgr.c`. It models the small set of BO-backed firmware tables that the Raven SMU10 implementation transfers between driver memory and firmware.

## Important APIs/Data Structures

- `MAX_SMU_TABLE`: fixed number of SMU10 table slots, set to 2.
- `struct smu_table_entry`: metadata and storage for one firmware table. It includes `version`, `size`, firmware `table_id`, GPU memory address `mc_addr`, CPU mapping `table`, and BO `handle`.
- `struct smu_table_array`: wrapper around `entry[MAX_SMU_TABLE]`.
- `struct smu10_smumgr`: private backend containing the SMU table array.

The header includes `rv_ppsmc.h` and `smu10_driver_if.h`, so table ids and structures used by the C implementation are available to users of this backend definition.

## Control Flow

The header itself has no executable control flow. Its structures are filled by `smu10_smu_init()`: table entries are allocated as kernel BOs, assigned versions and sizes, and mapped to firmware table ids. They are consumed by `smu10_copy_table_to_smc()` and `smu10_copy_table_from_smc()` when the generic `smum_smc_table_manager()` wrapper requests a transfer.

Cleanup is performed by `smu10_smu_fini()`, which uses each entry's BO handle, memory address, and CPU pointer to free the allocations.

## Dependencies

The types depend on AMDGPU BO declarations being visible through surrounding compilation context and on SMU10 firmware interface headers for table identifiers and table schemas. The C file associates the two slots with `Watermarks_t`/`TABLE_WATERMARKS` and `DpmClocks_t`/`TABLE_DPMCLOCKS`.

## Integration Points

`struct smu10_smumgr` is stored as `hwmgr->smu_backend` for the SMU10 callback table. The generic SMU manager does not inspect these fields directly; only SMU10 callbacks cast the backend to this type. The table entries form the shared contract between table allocation, mailbox address programming, HDP cache management, and caller-provided buffers.

## Risks

- `MAX_SMU_TABLE` must stay synchronized with the enum/index values used by the C file, such as `SMU10_WMTABLE` and `SMU10_CLOCKTABLE`.
- `struct smu_table_entry` stores both firmware ids and local indices; mixing those concepts in callers can transfer the wrong table.
- BO lifetime is tied to `hwmgr->smu_backend`; use after `smu10_smu_fini()` would dereference freed table mappings.

## Test/Build Signals

Compile-time validation occurs when `smu10_smumgr.c` indexes the table array and assigns SMU10 table ids. Runtime validation is successful allocation/free of both table BOs and successful table transfer through the SMU10 `smc_table_manager` callback.
