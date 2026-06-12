# Research: sources/linux/drivers/crypto/caam/debugfs.h

## Purpose
This header defines the public debugfs hooks used by other CAAM modules while providing no-op inline fallbacks when debugfs support is disabled.

## Important APIs/Data Structures
- `caam_debugfs_init()`: controller debugfs setup.
- `caam_debugfs_qi_congested()` and `caam_debugfs_qi_init()`: optional QI congestion helpers.
- Forward declarations for `struct dentry`, `struct caam_drv_private`, and `struct caam_perfmon`.

## Control Flow
At compile time, the header selects either external declarations or empty inline implementations based on `CONFIG_DEBUG_FS` and `CONFIG_CRYPTO_DEV_FSL_CAAM_CRYPTO_API_QI`. Runtime callers therefore do not need their own preprocessor guards.

## Dependencies
- Depends only on forward declarations and Kconfig symbols in this file.

## Integration Points
- Included by `ctrl.c` and `qi.c`.
- Encapsulates optional observability behavior behind a stable call surface.

## Risks
- Because disabled configurations compile to silent no-ops, missing debug output can be mistaken for logic failure unless the build configuration is checked.

## Test/Build Signals
- Primary build signal is whether callers compile cleanly in both `CONFIG_DEBUG_FS=y` and `n` configurations.
- No runtime logic exists in the fallback path.
