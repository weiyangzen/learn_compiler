# Research: sources/linux/drivers/ufs/core/ufs-fault-injection.h

## Purpose
This header declares the UFS fault-injection API and provides safe inline fallbacks when fault injection support is disabled.

## Important APIs/Data Structures
- `ufs_fault_inject_hba_init(struct ufs_hba *hba)` initializes per-HBA fault attributes.
- `ufs_trigger_eh(struct ufs_hba *hba)` reports whether to inject an error-handler trigger.
- `ufs_fail_completion(struct ufs_hba *hba)` reports whether to inject a completion timeout/failure.
- Disabled stubs do nothing and return `false`.

## Control Flow
The preprocessor selects real declarations when `CONFIG_SCSI_UFS_FAULT_INJECTION` is enabled and inline no-op behavior otherwise.

## Dependencies
Includes kernel config and type headers and forward-declares `struct ufs_hba`. Real implementations depend on `ufs-fault-injection.c`.

## Integration Points
UFS core code can call these hooks without feature-specific `#ifdef` blocks, keeping fault injection isolated behind the header.

## Risks
Stub behavior must match the safe production default: no injected faults. Signature drift between header and implementation would only appear in fault-injection-enabled builds.

## Test/Build Signals
Compile with `CONFIG_SCSI_UFS_FAULT_INJECTION=y` and disabled. Disabled builds should eliminate fault behavior while preserving call-site compilation.
