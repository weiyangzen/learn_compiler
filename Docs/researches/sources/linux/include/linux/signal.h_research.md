# Research: sources/linux/include/linux/signal.h

## Purpose
`signal.h` provides kernel signal helper APIs, siginfo copying, signal-set bit operations, pending-signal initialization, signal delivery declarations, default-action masks, kernel-thread signal helpers, alternate-signal-stack helpers, and proc rendering hooks.

## Important APIs/data structures
- Siginfo helpers include `copy_siginfo()`, `clear_siginfo()`, `copy_siginfo_to_external()`, `copy_siginfo_to_user()`, and `copy_siginfo_from_user()`.
- `enum siginfo_layout` classifies siginfo layouts for kill, timer, poll, fault variants, child, realtime, and syscall signals.
- Signal-set operations include `sigaddset()`, `sigdelset()`, `sigismember()`, `sigisemptyset()`, `sigequalsets()`, `sigorsets()`, `sigandsets()`, `sigandnsets()`, `signotset()`, `sigemptyset()`, `sigfillset()`, and low-32-bit mask helpers.
- Delivery and task APIs include `next_signal()`, `do_send_sig_info()`, `group_send_sig_info()`, `send_signal_locked()`, `sigprocmask()`, `set_current_blocked()`, `get_signal()`, `signal_setup_done()`, `exit_signals()`, and `kernel_sigaction()`.
- Default-action macros include `sig_kernel_only()`, `sig_kernel_coredump()`, `sig_kernel_ignore()`, `sig_kernel_stop()`, `sig_specific_sicodes()`, and `sig_fatal()`.
- Alternate stack APIs include `restore_altstack()`, `__save_altstack()`, `unsafe_save_altstack()`, and optional `sigaltstack_size_valid()`.

## Control flow
Signal producers copy or create `kernel_siginfo_t`, choose delivery helpers for task or group scope, and enqueue pending signals. Signal-set helpers update masks used for blocking and pending selection. The receiving side calls `get_signal()` to choose a deliverable signal, then `signal_setup_done()` after architecture frame setup. Kernel threads can mark selected signals as handled through `allow_signal()` or `allow_kernel_signal()`.

## Dependencies
The header includes bug, list, signal type, and string helpers; it conditionally includes bitops when architecture-specific signal bit operations are absent. It depends heavily on UAPI signal constants via `signal_types.h`, and references task, pid type, pt_regs, seq_file, user pointers, and current task state.

## Integration points
This header connects the signal core, architecture signal-frame setup, process exit, procfs status rendering, kernel threads, user-copy paths, and alternate stack management. Architecture overrides can provide signal bit operations and address untagging behavior through `arch_untagged_si_addr()`.

## Risks
Signal numbering is one-based while bit positions are zero-based, so helpers subtract one internally. `_NSIG_WORDS` switch statements assume supported word counts and deliberately trigger `BUILD_BUG()` otherwise. `copy_siginfo_to_external()` zeroes the expansion area to avoid leaking kernel data. Default-action masks must stay aligned with POSIX and architecture-specific signal availability such as `SIGEMT`.

## Test/build signals
Build coverage should include architectures with and without `__HAVE_ARCH_SIG_BITOPS`, dynamic sigframe configurations, and procfs. Runtime signals include signal mask manipulation, user siginfo copy in both directions, fatal/default action selection, realtime signal queuing, kernel-thread signal handling, alternate stack save/restore, and tagged-address behavior where architectures override untagging.
