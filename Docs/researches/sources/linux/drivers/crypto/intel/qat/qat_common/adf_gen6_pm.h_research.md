# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_pm.h

## Purpose
This header defines the smaller generation-6 PM register and field set used by PM debug/status reporting in this subset.

## Important APIs/Data Structures
- PM register offsets: `ADF_GEN6_PM_STATUS` and `ADF_GEN6_PM_INTERRUPT`.
- PM error-source bit `ADF_GEN6_PM_SOU`.
- Field masks for PM init state, current PM state, idle filter/enable, fuse PM-enable bits, SSM PM enable, and domain-powered-up state.
- Debugfs initializer declaration `adf_gen6_init_dev_pm_data()` under `CONFIG_DEBUG_FS`.

## Control Flow
The header is declarative. The only conditional behavior is the debugfs stub compiled when `CONFIG_DEBUG_FS` is disabled.

## Dependencies
It includes `linux/bits.h`, `linux/time.h`, and a forward declaration of `struct adf_accel_dev`.

## Integration Points
The constants are used by `adf_gen6_pm_dbgfs.c` to decode firmware PM-info payloads and append live PM interrupt CSR values.

## Risks
Compared with gen4, the PM contract here is slimmer, so consumers may be tempted to infer unsupported fields. The masks must remain aligned with the firmware/admin PM-info layout for debugfs output to remain trustworthy.

## Test/Build Signals
This header’s main build signal is consistent use by the gen6 PM debugfs implementation. Functional validation is coherent PM status output for gen6 devices.
