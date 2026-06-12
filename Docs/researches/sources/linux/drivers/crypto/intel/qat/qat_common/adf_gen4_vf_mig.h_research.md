# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_vf_mig.h

## Purpose
This header declares the generation-4 VF migration ops initializer.

## Important APIs/Data Structures
- Includes `adf_accel_devices.h`.
- Declares `void adf_gen4_init_vf_mig_ops(struct qat_migdev_ops *vfmig_ops);`.

## Control Flow
The header has no executable logic. It exposes the function that wires generation-4 migration behavior into a generic migration-device ops table.

## Dependencies
It relies on the migration ops type being available through the included device header.

## Integration Points
This is the only public interface needed by code that wants to install gen4 VF migration support.

## Risks
The interface is intentionally minimal; semantic complexity sits in the implementation. Callers must supply a valid `qat_migdev_ops` structure to be populated.

## Test/Build Signals
Successful linkage against `adf_gen4_vf_mig.c` is the main signal. Runtime coverage comes from any code path enabling VF migration on gen4 devices.
