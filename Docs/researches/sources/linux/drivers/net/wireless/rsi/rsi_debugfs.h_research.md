# Research: sources/linux/drivers/net/wireless/rsi/rsi_debugfs.h

## Purpose
`rsi_debugfs.h` declares or stubs the RSI debugfs integration. It lets the rest of the driver call debugfs initialization and removal unconditionally while compiling either real debugfs support or no-op inline stubs depending on `CONFIG_RSI_DEBUGFS`.

## Important APIs/data structures
- `rsi_init_dbgfs(struct rsi_hw *adapter)` initializes debugfs entries when debugfs support is enabled, or returns success as a no-op stub otherwise.
- `rsi_remove_dbgfs(struct rsi_hw *adapter)` removes debugfs entries when enabled, or does nothing otherwise.
- `struct rsi_dbg_files` describes a debugfs file by name, permissions, file operations, and data pointer.
- `struct rsi_debugfs` stores the debugfs root directory and the debugfs file descriptors for an adapter.

## Control flow
This header has conditional declaration flow. When `CONFIG_RSI_DEBUGFS` is disabled, the inline stub versions compile into callers and make debugfs setup/removal a no-op. When enabled, it declares the real functions implemented in the debugfs source file outside this work item. `rsi_mac80211_attach()` calls `rsi_init_dbgfs()` after successful `ieee80211_register_hw()`, and `rsi_mac80211_detach()` calls `rsi_remove_dbgfs()` before freeing the debugfs allocation.

## Dependencies
- Includes `rsi_main.h` for `struct rsi_hw` and driver state.
- Includes Linux `debugfs.h` when real debugfs support is enabled.
- Depends on an implementation file for actual file operations under `CONFIG_RSI_DEBUGFS`.

## Integration points
- mac80211 attach/detach owns debugfs lifetime.
- USB setup may adjust `adapter->num_debugfs_entries` because USB needs fewer entries than the default maximum.
- Debugfs entries expose internal state from `struct rsi_common`/`struct rsi_hw` to developers and test environments.

## Risks
- Callers allocate/free `adapter->dfsentry` around debugfs operations; lifetime must match whether debugfs init partially succeeds.
- Conditional stubs can hide missing debugfs coverage in builds without `CONFIG_RSI_DEBUGFS`.
- File-operation data pointers must not outlive the adapter after disconnect.
- Changes to `MAX_DEBUGFS_ENTRIES` or USB's reduced entry count must stay consistent with the implementation.

## Test/build signals
- Build signals include successful compilation with and without `CONFIG_RSI_DEBUGFS`.
- Runtime success signals: debugfs directory and expected files appear after mac80211 attach and disappear after detach when enabled.
- Failure signals: dangling debugfs entries after disconnect, NULL `dfsentry` dereferences, or missing stubs in non-debugfs builds.
