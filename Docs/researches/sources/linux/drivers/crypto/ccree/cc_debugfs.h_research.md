# Research: sources/linux/drivers/crypto/ccree/cc_debugfs.h

## Purpose
This header provides the `debugfs` lifecycle API for the ccree driver and supplies no-op inline stubs when `CONFIG_DEBUG_FS` is disabled.

## Important APIs/Data Structures
- Real declarations under `CONFIG_DEBUG_FS`:
  - `cc_debugfs_global_init()`
  - `cc_debugfs_global_fini()`
  - `cc_debugfs_init()`
  - `cc_debugfs_fini()`
- Stub implementations in the `#else` branch return success or no-op so the rest of the driver can call the API unconditionally.

## Control Flow
- `cc_driver.c` always calls the debugfs hooks. This header selects whether those calls bind to the implementation in `cc_debugfs.c` or to inline stubs.
- The stubbed `cc_debugfs_init()` returns `0`, ensuring lack of debugfs support never blocks driver probe.

## Dependencies
- Depends on `struct cc_drvdata` from the driver stack, but intentionally avoids including extra headers beyond what the includer already provides.

## Integration Points
- This is the compile-time seam between the main driver lifecycle and optional observability support.
- The no-op branch keeps probe/remove code simple by avoiding `#ifdef` logic in `cc_driver.c`.

## Risks
- The closing comment references `__CC_SYSFS_H__` rather than the actual guard name, which is harmless but suggests header-comment drift.
- Because stubs silently succeed, missing debugfs support is invisible unless the operator expects the filesystem entries.

## Test/Build Signals
- Build signal: different symbol bodies are selected purely by `CONFIG_DEBUG_FS`.
- Runtime signal: when debugfs is disabled, probe still succeeds and there are no debugfs side effects by design.

