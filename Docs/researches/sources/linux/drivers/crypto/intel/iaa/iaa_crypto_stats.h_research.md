# Research: sources/linux/drivers/crypto/intel/iaa/iaa_crypto_stats.h

## Purpose
This header is the feature gate for IAA crypto statistics. It exposes the debugfs lifecycle hooks and counter-update helpers when statistics are enabled, and replaces them with no-op inline stubs otherwise.

## Important APIs/Data Structures
- Declares `iaa_crypto_debugfs_init()` and `iaa_crypto_debugfs_cleanup()`.
- Declares per-module and per-workqueue update helpers such as `update_total_decomp_calls()` and `update_wq_decomp_bytes()`.
- Uses `struct idxd_wq *` in the per-workqueue API, tying the interface to IDXD-managed IAA workqueues.

## Control Flow
- When `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS` is enabled, callers resolve to the real functions in `iaa_crypto_stats.c`.
- When the config is disabled, every symbol collapses to a trivial inline that either returns `0` or does nothing, letting the rest of the driver call the interface unconditionally.

## Dependencies
- Depends on Kconfig selecting `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS`.
- Depends on the translation unit seeing a declaration for `struct idxd_wq`; the header only references the type, it does not define it.

## Integration Points
- Intended to be included by the main IAA crypto implementation so fast-path code can update statistics without scattering preprocessor checks.
- The header enforces a stable call surface between the optional stats module and the rest of the driver.

## Risks
- The interface is write-only from the perspective of callers; if counters or debugfs files evolve, callers will not see type-level pressure beyond function names.
- Because disabled builds compile to silent no-ops, missing statistics in testing can be a configuration issue rather than a runtime bug.

## Test/Build Signals
- The strongest signal is conditional compilation behavior: builds with stats disabled should still link because every symbol has an inline fallback.
- Builds with stats enabled must also compile `iaa_crypto_stats.c`; otherwise unresolved references would appear.
- Runtime validation comes from observing debugfs initialization and changing counters after IAA operations.
