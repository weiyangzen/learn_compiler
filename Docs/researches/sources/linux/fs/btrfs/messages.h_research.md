# Research: sources/linux/fs/btrfs/messages.h

## Purpose
This header defines Btrfs logging, debug, assertion, filesystem-error, panic, and 32-bit limit interfaces. It is the common diagnostics header used throughout Btrfs code and wraps kernel printk/BUG facilities in Btrfs-specific macros.

## Important APIs/Data Structures
- Logging macros include `btrfs_crit`, `btrfs_err`, `btrfs_warn`, `btrfs_info`, and ratelimited variants.
- Debug macros include `btrfs_debug` and `btrfs_debug_rl`, with dynamic-debug, `DEBUG`, and no-op forms.
- `ASSERT(cond, ...)` is a configurable assertion macro with optional formatted detail under `CONFIG_BTRFS_ASSERT`.
- `DEBUG_WARN()` emits only under `CONFIG_BTRFS_DEBUG`.
- Error APIs are `__btrfs_handle_fs_error`, `btrfs_handle_fs_error`, `btrfs_decode_error`, `__btrfs_panic`, and `btrfs_panic`.
- On 32-bit builds it defines `BTRFS_32BIT_MAX_FILE_SIZE`, `BTRFS_32BIT_EARLY_WARN_THRESHOLD`, and warning/error declarations.

## Control Flow
Normal logging macros enter an RCU read-side section and call `_btrfs_printk()` when printk is enabled. Ratelimited wrappers add a static ratelimit state at each call site before printing. Debug macros either route through dynamic debug, compile into debug printk calls, or compile to no-ops while consuming `fs_info`.

`ASSERT()` compiles the condition even when assertions are disabled. When enabled, it verifies the optional format at compile time, prints the failed condition with file and line, optionally includes caller detail, and calls `BUG()`.

`btrfs_handle_fs_error()` injects `__func__` and `__LINE__` into the implementation. `btrfs_panic()` similarly records call-site information and then always calls `BUG()` if the implementation did not panic.

## Dependencies
The header depends on kernel printk, bug/assertion support, RCU via macro bodies, config symbols, and basic types. It forward declares `struct btrfs_fs_info` to keep the header broadly includable.

## Integration Points
- `messages.c` provides the function bodies used by the macros.
- All Btrfs source files can use these macros without directly depending on printk formatting details.
- Assertion and panic macros are used for internal invariants in tree, ordered extent, cache, and I/O code.
- Error handling macros integrate filesystem state changes and log context through `fs_info`.

## Risks
- The `DEBUG` branch defines `btrfs_debug_rl` with `LOGLEVEl_DEBUG`, which appears typo-prone and would matter if that branch is compiled.
- Assertion macro preprocessor handling relies on compiler support for `__VA_OPT__`.
- Format strings are call-site controlled; the helper `verify_assert_printk_format()` only checks assertion format structure under assertion builds.
- Ratelimited logging can obscure repeated errors, so critical paths should choose normal or ratelimited macros intentionally.

## Test/Build Signals
- Build matrix should include `CONFIG_PRINTK`, `CONFIG_DYNAMIC_DEBUG`, `DEBUG`, `CONFIG_BTRFS_ASSERT`, `CONFIG_BTRFS_DEBUG`, and 32-bit builds.
- Assertion tests should verify `ASSERT(cond)`, `ASSERT(cond, "msg")`, and formatted assertion variants compile.
- Runtime tests should exercise normal and ratelimited message paths plus forced filesystem error handling through `btrfs_handle_fs_error()`.
