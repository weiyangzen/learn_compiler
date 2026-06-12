# Research: sources/linux/drivers/ufs/core/ufs-debugfs.h

## Purpose
This header exposes the UFS debugfs lifecycle and exception-event hooks while providing no-op stubs when debugfs is disabled.

## Important APIs/Data Structures
- Real declarations under `CONFIG_DEBUG_FS`: `ufs_debugfs_init()`, `ufs_debugfs_exit()`, `ufs_debugfs_hba_init()`, `ufs_debugfs_hba_exit()`, and `ufs_debugfs_exception_event()`.
- Fallback static inlines compile callers away when debugfs support is absent.
- Forward declaration `struct ufs_hba` avoids requiring the full UFS host definition in every includer.

## Control Flow
Callers can invoke debugfs setup, teardown, and event hooks unconditionally. The preprocessor selects real functions or empty stubs based on `CONFIG_DEBUG_FS`.

## Dependencies
The real implementation depends on Linux debugfs and UFS host structures. The header itself depends only on init/types headers and the feature symbol.

## Integration Points
Used by UFS core initialization and HBA lifecycle code to create `/sys/kernel/debug/ufshcd/...` entries when debugfs is present.

## Risks
The public function signatures must match `ufs-debugfs.c`; mismatch would break only debugfs-enabled builds. Empty stubs mean callers must not depend on side effects when debugfs is disabled.

## Test/Build Signals
Compile with `CONFIG_DEBUG_FS=y` to verify real symbol linkage and with debugfs disabled to verify all callers compile through the inline stubs.
