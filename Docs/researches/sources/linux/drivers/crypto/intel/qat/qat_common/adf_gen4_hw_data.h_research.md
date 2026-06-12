# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_hw_data.h

## Purpose
This header defines generation-4 hardware constants and declares the broader helper interface implemented in `adf_gen4_hw_data.c`. It also introduces the per-VF migration-private structure used by VF migration code.

## Important APIs/Data Structures
- PCI BAR constants, fuse offsets, accelerator counts, MSI-X routing offsets, bank/ring topology constants, arbiter/admin offsets, watchdog constants, ring reset/drain registers, error-source registers, rate-limiting offsets, and PF/VM mailbox offsets.
- `struct adf_gen4_vfmig`: stores an `adf_mstate_mgr` pointer plus `bank_stopped[]` flags for migration.
- Enums `icp_qat_gen4_slice_mask` and `adf_gen4_rp_groups`.
- Function declarations for BAR metadata, interrupt/error helpers, ring reset/drain, thread/arbiter mapping, service support, DC ops, and rate-limiting slice helpers.

## Control Flow
The header itself is declarative. Most “logic” is encoded as constants and offset macros that other code uses to build loops or choose register targets.

## Dependencies
It includes `linux/units.h`, `adf_accel_devices.h`, `adf_cfg_common.h`, and `adf_dc.h` for device types, service-map constants, and DC op declarations.

## Integration Points
The constants are shared across hardware bring-up, PF/VF communication, VF migration, RAS, PM, and service-management code. `struct adf_gen4_vfmig` directly links this header to `adf_gen4_vf_mig.c`.

## Risks
Because many subsystems consume these offsets, a bad constant would have broad blast radius. The ring topology constants also drive assumptions in migration and service-mapping code, so they must stay synchronized with the actual hardware description.

## Test/Build Signals
Successful compilation of the gen4 common sources depends on this header being internally consistent. Runtime validation comes from correct BAR selection, ring reset behavior, PMISC/ETR accesses, and PF/VF mailbox addressing.
