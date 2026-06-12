# Research: sources/linux/drivers/ufs/core/ufs-fault-injection.c

## Purpose
This file implements optional UFS fault injection controls for triggering error-handler paths and completion timeouts.

## Important APIs/Data Structures
- Public APIs: `ufs_fault_inject_hba_init()`, `ufs_trigger_eh()`, and `ufs_fail_completion()`.
- Static module parameters: `trigger_eh` and `timeout`, each parsed through custom `kernel_param_ops`.
- `DECLARE_FAULT_ATTR()` instances hold generic fault-injection state for error-handler and timeout injection.

## Control Flow
- Module parameter writes call `setup_fault_attr()` and save the original string for reads.
- HBA init copies the global fault attributes into `hba->trigger_eh_attr` and `hba->timeout_attr`, and optionally creates debugfs attributes when `CONFIG_FAULT_INJECTION_DEBUG_FS` is enabled.
- Runtime hooks call `should_fail()` with a single unit of fault space and return booleans to the core error/completion paths.

## Dependencies
Depends on Linux generic fault injection, module parameter parsing, debugfs support for optional per-HBA debugfs controls, and UFS HBA fields that store `fault_attr` copies.

## Integration Points
The companion header lets UFS core code call the hooks unconditionally under `CONFIG_SCSI_UFS_FAULT_INJECTION`. The hooks are used to test UFS error recovery and abort/timeout handling.

## Risks
Fault parameters are global templates copied into each HBA at init, so changing parameters after probe may not update already initialized HBA attributes unless debugfs is used. Fault injection intentionally destabilizes I/O paths and must remain config-gated.

## Test/Build Signals
Builds through `ufshcd-core-$(CONFIG_SCSI_UFS_FAULT_INJECTION)`. Functional signals are module parameter parsing acceptance/rejection and reproducible injection through `trigger_eh` and `timeout` paths during UFS error-handler testing.
