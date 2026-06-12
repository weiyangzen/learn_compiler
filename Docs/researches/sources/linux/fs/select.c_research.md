# Research: sources/linux/fs/select.c

## Purpose
This file implements the Linux `select`, `pselect`, `poll`, and `ppoll` syscall machinery. It manages user fd sets or pollfd arrays, registers wait queue entries with file `->poll` callbacks, sleeps until an event, timeout, or signal, and copies readiness results back to userspace.

## Important APIs/Data Structures
- `poll_initwait` and `poll_freewait` initialize and release `struct poll_wqueues`.
- `poll_select_set_timeout` converts relative user timeouts into absolute `timespec64` deadlines.
- `select_estimate_accuracy` computes timer slack for select/poll sleeps.
- `fd_set_bits` holds input and result bitmaps for select.
- `struct poll_list` stores page-sized chunks of user `struct pollfd` entries for poll.
- `core_sys_select`, `do_sys_poll`, `do_pselect`, and syscall wrappers implement the exported syscall paths.
- Compat helpers translate 32-bit fd bitmaps, timespecs, timevals, and sigset argument packs.

## Control Flow
The wait-table path starts with `poll_initwait`, which sets `__pollwait` as the callback used by `poll_wait`. File poll methods call into that callback to allocate a `poll_table_entry`, take a file reference, and add a wait queue entry. Wakeups set `pwq->triggered` with barrier pairing and wake the polling task.

For select, `core_sys_select` bounds `n` by the current fd table, allocates six bitmaps, copies user fd sets, zeroes result sets, and calls `do_select`. `do_select` validates open fds, repeatedly calls each selected file's `vfs_poll`, records result bits, optionally busy-polls network sockets, sleeps with `poll_schedule_timeout`, and exits on readiness, timeout, signal, or wait-table error.

For poll, `do_sys_poll` copies user pollfds into stack and page chunks, calls `do_poll`, then writes only `revents` back. `do_poll` walks each pollfd, calls `do_pollfd`, records revents, and shares the same wait, busy-poll, timeout, and signal logic.

`poll_select_finish` restores saved signal masks, optionally writes remaining timeout to userspace unless `STICKY_TIMEOUTS` applies, and converts restart errors when timeout copyback is impossible.

## Dependencies
The implementation depends on fdtable RCU access, file references through `CLASS(fd, f)`, VFS `vfs_poll`, wait queues, hrtimers, scheduler state, signal-mask helpers, uaccess helpers, compat bitmap helpers, allocation APIs, and optional network busy polling.

## Integration Points
All poll-capable file types integrate through their `->poll` callbacks and `poll_wait`. `signalfd.c` in this work item is one direct consumer. Syscall restart uses `current->restart_block`. Architecture compat and legacy syscall variants enter the same core select/poll loops after translating user ABI types.

## Risks
Correctness depends on subtle memory barriers between wakeups and sleep-loop event checks. Timeout validation is security-sensitive; the native timeval path rejects negative components before normalization to avoid wraparound. Large fd counts require careful allocation-size overflow checks. Compat select duplicates native logic and must stay synchronized. Lock and reference cleanup through `poll_freewait` is mandatory to avoid dangling waiters or leaked file references.

## Test/Build Signals
Build signals include native syscalls, optional `CONFIG_COMPAT`, `CONFIG_COMPAT_32BIT_TIME`, and `__ARCH_WANT_SYS_OLD_SELECT`. Runtime coverage should include invalid fd handling, zero timeout, indefinite timeout, signal interruption and restart, timeout copyback, pselect/ppoll signal mask restoration, high fd counts, and file-specific wakeups.
