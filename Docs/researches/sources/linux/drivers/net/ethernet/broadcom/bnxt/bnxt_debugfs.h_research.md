# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_debugfs.h

## Purpose
`bnxt_debugfs.h` declares bnxt debugfs lifecycle hooks and provides no-op stubs when debugfs support is disabled.

## Important APIs/Data Structures
The header declares or defines `bnxt_debug_init()`, `bnxt_debug_exit()`, `bnxt_debug_dev_init()`, and `bnxt_debug_dev_exit()`. With `CONFIG_DEBUG_FS`, these are external functions implemented in `bnxt_debugfs.c`. Without `CONFIG_DEBUG_FS`, they are static inline empty functions.

The only explicit data dependency is `struct bnxt`, used as the per-device argument for device debugfs setup and teardown.

## Control Flow
The header's conditional compilation controls whether callers link to real debugfs code or compile away debugfs lifecycle operations. This lets module and device lifecycle code call the hooks unconditionally without wrapping every call site in preprocessor conditionals.

## Dependencies
It includes `<linux/bnxt/hsi.h>` and `bnxt.h`, which provide hardware constants and `struct bnxt`. The real implementation additionally depends on debugfs, but users of this header do not need to handle that dependency directly.

## Integration Points
Driver module initialization and cleanup integrate through `bnxt_debug_init()` and `bnxt_debug_exit()`. Per-device probe/open-style setup and teardown integrate through `bnxt_debug_dev_init()` and `bnxt_debug_dev_exit()`.

## Risks
Because the disabled stubs silently do nothing, tests that expect debugfs files must ensure `CONFIG_DEBUG_FS` is enabled. Including `bnxt.h` from this header also pulls a large driver-private dependency into any source that includes debugfs declarations.

## Test/Build Signals
Build both debugfs-enabled and debugfs-disabled configurations. The enabled build should link against `bnxt_debugfs.c`; the disabled build should have no unresolved symbols and no runtime debugfs output.
