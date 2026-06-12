# Research: sources/linux/fs/ocfs2/super.h

## Purpose
This header exposes OCFS2 superblock-level error and signal helper APIs to the rest of the filesystem. It centralizes the public wrappers that annotate errors with the calling function name.

## Important APIs and Data Structures
`__ocfs2_error()` logs on-disk corruption and returns the filesystem's configured error action. `ocfs2_error()` wraps it with `__PRETTY_FUNCTION__`. `__ocfs2_abort()` logs a critical abort condition and drives stricter failure behavior; `ocfs2_abort()` wraps it similarly. `ocfs2_block_signals()` and `ocfs2_unblock_signals()` save and restore the current task signal mask around critical in-kernel sections.

## Control Flow
Callers invoke `ocfs2_error(sb, fmt, ...)` when corruption or impossible on-disk state is detected. The implementation in `super.c` marks the filesystem errored and either returns `-EIO`, remounts readonly, or panics depending on mount options. Critical paths call `ocfs2_abort()` when continuing is unsafe. Signal helpers block all signals and later restore the saved mask; they use `BUG_ON()` because the kernel sigprocmask calls should not fail with valid signal sets.

## Dependencies
The header depends on `struct super_block`, `sigset_t`, variadic printf checking, and the implementation in `super.c`. It is included by lower OCFS2 subsystems such as suballocation that need to report corruption without depending on mount internals.

## Integration Points
Allocator validation, block descriptor checks, journaling-related paths, and other metadata readers use these helpers to route corruption policy through the mounted superblock. The wrappers preserve the original function name in logs, which helps connect low-level validation failures to the subsystem that found them.

## Risks
Using `ocfs2_error()` for recoverable local read errors would unnecessarily mark the filesystem errored; callers should reserve it for real corruption or impossible metadata. Conversely, using plain logging for fatal metadata corruption bypasses readonly/panic policy. Signal helper callers must always restore the saved mask.

## Test and Build Signals
Build signals include printf-format checking and all users resolving the wrappers to `super.c`. Runtime signals include clear `OCFS2: ERROR` or abort log entries with function names, correct mount-option behavior for `errors=continue`, `errors=remount-ro`, and `errors=panic`, and no leaked blocked signal masks around critical sections.
