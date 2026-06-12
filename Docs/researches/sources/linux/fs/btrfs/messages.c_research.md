# Research: sources/linux/fs/btrfs/messages.c

## Purpose
This file implements Btrfs logging, error decoding, filesystem error handling, 32-bit address-limit warnings, and fatal panic reporting. It provides the runtime backing for the logging and assertion macros declared in `messages.h`.

## Important APIs/Data Structures
- Public functions are `btrfs_decode_error`, `__btrfs_handle_fs_error`, `_btrfs_printk`, `btrfs_warn_32bit_limit`, `btrfs_err_32bit_limit`, and `__btrfs_panic`.
- `fs_state_chars[]` maps selected filesystem state bits to compact characters appended to log prefixes.
- `btrfs_state_to_string()` builds the optional ` state ...` suffix for printk messages.
- `logtypes[]` maps kernel log levels to textual Btrfs log type names.
- `printk_limits[]` provides one ratelimit state per log level when `CONFIG_PRINTK` is enabled.

## Control Flow
`btrfs_decode_error()` maps common negative errno values to human-readable strings, with special meanings for corruption (`-EUCLEAN`) and readonly-after-error (`-EROFS`).

`__btrfs_handle_fs_error()` is called through `btrfs_handle_fs_error()`. It ignores safe `-EROFS` reports on already-readonly superblocks, prints a critical message with device, function, line, errno, decoded error, optional state, and optional caller format, stores the error in `fs_info->fs_error`, and after mount completion forces the filesystem readonly while stopping discard.

`_btrfs_printk()` formats normal Btrfs messages. It applies per-level ratelimiting unless debug is enabled, appends device and state information when `fs_info` is present, and emits through `_printk`.

The 32-bit limit helpers print one-time warnings/errors using filesystem flags. `__btrfs_panic()` prints or panics based on mount options, then returns to the macro that calls `BUG()`.

## Dependencies
The implementation depends on kernel printk, ratelimit, va_format, panic, bit operations, superblock readonly state, and compile-time config guards. Btrfs dependencies include filesystem state bits, mount options, discard stop, superblock access, and filesystem flag bits.

## Integration Points
- `messages.h` macros call these functions for `btrfs_err`, `btrfs_warn`, `btrfs_info`, `btrfs_debug`, `btrfs_handle_fs_error`, and `btrfs_panic`.
- Almost every Btrfs subsystem depends on this file for diagnostics and forced-readonly error handling.
- Discard integration is explicit: fatal filesystem errors stop discard before marking the superblock readonly.
- 32-bit limit checks are consumed by address-space and metadata code that can approach page-cache address limits.

## Risks
- Error handling must not force readonly before the superblock is born during mount, but must force readonly for mounted writable filesystems.
- Re-entering error paths on an already readonly superblock must avoid misleading or unsafe state changes.
- Printk ratelimiting can hide floods of lower-priority messages; the file uses one state per log level to avoid suppressing more severe messages.
- `btrfs_state_to_string()` relies on state-bit/count consistency and warns if unexpected bits are set.
- `__btrfs_panic()` uses a `va_list` before calling either `panic()` or `btrfs_crit()`; format handling must stay correct.

## Test/Build Signals
- Config builds with and without `CONFIG_PRINTK`, `CONFIG_PRINTK_INDEX`, 32-bit word size, and debug options should compile all guarded paths.
- Fault-injection tests should verify `btrfs_handle_fs_error()` records `fs_error`, stops discard, and forces readonly after mount.
- Logging tests should verify device/state prefixes, ratelimited wrappers, decoded errno strings, and one-time 32-bit warnings.
- Panic-on-fatal-error mount option tests should distinguish panic behavior from `BUG()` fallback.
