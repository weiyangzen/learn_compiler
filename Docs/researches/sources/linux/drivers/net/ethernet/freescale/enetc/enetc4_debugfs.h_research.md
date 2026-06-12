# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc4_debugfs.h

## Purpose
This header provides the ENETC4 debugfs integration boundary. It lets ENETC4 PF code call debugfs setup and teardown regardless of whether `CONFIG_DEBUG_FS` is enabled.

## Important APIs/data structures
When debugfs is enabled, it declares `enetc_create_debugfs(struct enetc_si *si)` and `enetc_remove_debugfs(struct enetc_si *si)`. When debugfs is disabled, it provides static inline no-op implementations with the same signatures.

The only data type referenced is `struct enetc_si`, which is expected to be visible to including C files through ENETC headers.

## Control flow
The compile-time control flow is controlled by `IS_ENABLED(CONFIG_DEBUG_FS)`. Enabled builds call the implementation in `enetc4_debugfs.c`; disabled builds inline empty functions, avoiding conditional call sites in the driver.

## Dependencies
The header depends on `CONFIG_DEBUG_FS` and the definition or forward visibility of `struct enetc_si`. It has no direct debugfs include dependency because the disabled path does not need debugfs types.

## Integration points
`enetc4_debugfs.c` implements the enabled declarations. The ENETC4 PF driver can include this header and call create/remove during netdev or PF setup/teardown without adding its own preprocessor branches.

## Risks
If a caller includes this header without first declaring `struct enetc_si`, compilation can fail. The no-op stubs intentionally hide the absence of debugfs, so runtime tests must account for debugfs files being optional.

## Test/build signals
Build both `CONFIG_DEBUG_FS=y` and `CONFIG_DEBUG_FS=n` configurations. Enabled builds should link against `enetc4_debugfs.c`; disabled builds should compile call sites with inline stubs and no unresolved symbols.
