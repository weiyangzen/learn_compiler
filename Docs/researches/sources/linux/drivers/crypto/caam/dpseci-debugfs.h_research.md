# Research: sources/linux/drivers/crypto/caam/dpseci-debugfs.h

## Purpose
This header exposes optional debugfs hooks for DPAA2/DPSECI CAAM devices and compiles them away when debugfs support is disabled.

## Important APIs/Data Structures
- `dpaa2_dpseci_debugfs_init(struct dpaa2_caam_priv *priv)`
- `dpaa2_dpseci_debugfs_exit(struct dpaa2_caam_priv *priv)`
- Includes `caamalg_qi2.h` for the DPAA2 private structure definition.

## Control Flow
At compile time, the header selects either external declarations or empty inline functions based on `CONFIG_DEBUG_FS`.

## Dependencies
- Kernel dcache/debugfs types.
- DPAA2 CAAM private state from `caamalg_qi2.h`.

## Integration Points
- Used by DPAA2-specific CAAM code outside this subset to add/remove queue-stat observability.

## Risks
- Like the classic debugfs header, the no-op fallback can make missing instrumentation look like runtime failure if configuration is not checked.

## Test/Build Signals
- Successful compilation in both debugfs-enabled and disabled builds is the main signal.
