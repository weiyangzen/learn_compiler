# Research: sources/linux/arch/arm64/kernel/sys_compat.c

## Purpose
- Handles arm-private compat syscalls that are not part of the ordinary compat table.
- Primarily supports AArch32 cache flush and TLS setup conventions on arm64.

## Important APIs/Data Structures
- `compat_arm_syscall(struct pt_regs *regs, int scno)` is the dispatcher.
- `do_compat_cache_op` and `__do_compat_cache_op` perform user cache clean+invalidate over a virtual range.
- Uses `current->thread.uw.tp_value` and writes `tpidrro_el0` for TLS setup.

## Control Flow
- Validates cacheflush arguments, checks user access, and processes the range in page-sized chunks.
- When workaround `ARM64_WORKAROUND_1542419` is active, performs an inner-shareable TLBI before user cache maintenance.
- Handles `__ARM_NR_compat_set_tls` by updating the thread TLS value and hardware register.
- Returns `-ENOSYS` for reserved compat arm syscall numbers below `__ARM_NR_COMPAT_END`; otherwise reports a bad compat syscall as `SIGILL`.

## Dependencies
- Depends on compat task state, user cache maintenance helpers, TLBI helpers, and signal/ptrace fault reporting via `arm64_notify_die`.

## Integration Points
- Called from `do_ni_syscall()` in `syscall.c` when a compat task issues an otherwise unrecognized syscall number.
- Preserves arm userspace conventions that do not map cleanly onto the main compat table.

## Risks
- User-range cache operations are security- and correctness-sensitive; partial progress is intentionally interruptible by fatal signals.
- TLS update ordering uses a barrier to avoid context-switch corruption, so casual refactoring would be risky.
- The split between `-ENOSYS` and `SIGILL` is ABI-visible for feature probing code.

## Test/Build Signals
- The file has explicit erratum handling and rescheduling points, indicating long-running compat cache flushes are expected.
- Signal injection through `arm64_notify_die` is a direct runtime diagnostic path for malformed compat arm syscalls.
