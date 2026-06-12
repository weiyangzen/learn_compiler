# Research: sources/linux/drivers/ras/debugfs.h

## Purpose
`debugfs.h` provides the minimal RAS-internal declaration for obtaining the RAS debugfs root while compiling cleanly when debugfs is disabled.

## Important APIs/Data Structures
- `struct dentry *ras_get_debugfs_root(void)` is declared when `CONFIG_DEBUG_FS` is enabled.
- A static inline stub returns NULL when debugfs is not enabled.
- Include guard: `__RAS_DEBUGFS_H__`.

## Control Flow
There is no runtime control flow in the header. Compile-time `IS_ENABLED(CONFIG_DEBUG_FS)` selects either the real external function declaration or a NULL-returning inline fallback.

## Dependencies
The header includes `<linux/debugfs.h>` for `struct dentry`. It assumes the real implementation is provided by `debugfs.c` in debugfs-enabled builds.

## Integration Points
`cec.c` and `amd/fmpm.c` include this header to locate the RAS debugfs root. The NULL stub makes those callers naturally skip debugfs creation on non-debugfs builds.

## Risks
Only the root accessor is covered by the stub; other debugfs symbols are still referenced directly by source files that create files and therefore must be guarded by the relevant Kconfig/build dependencies. Callers must always handle a NULL root.

## Test/Build Signals
Build signals are successful compilation with both debugfs-enabled and debugfs-disabled configurations. Runtime behavior is visible through callers skipping optional debugfs nodes when the stub returns NULL.
