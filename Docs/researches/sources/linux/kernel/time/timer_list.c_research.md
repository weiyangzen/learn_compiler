# Research: sources/linux/kernel/time/timer_list.c

## Purpose
`timer_list.c` implements diagnostic dumping of active high-resolution timers and tick devices. It backs `/proc/timer_list` when procfs is enabled and also provides SysRq output through `sysrq_timer_list_show()`.

## Important APIs/Data Structures
- `struct timer_list_iter`: seq_file iterator state with CPU index, pass selector, and captured `now`.
- `SEQ_printf()`: shared formatter that writes either to a `seq_file` or the console.
- `print_timer()`, `print_active_timers()`, `print_base()`, `print_cpu()`: hrtimer and per-CPU state printers.
- `print_tickdevice()` and `timer_list_show_tickdevices_header()`: clockevent/tick-device diagnostics under `CONFIG_GENERIC_CLOCKEVENTS`.
- `sysrq_timer_list_show()`: console dump entry point.
- `timer_list_sops`: procfs seq_operations for `/proc/timer_list`.

## Control Flow
The procfs iterator captures `ktime_get()` once at offset zero, starts with a header row, walks online CPUs for hrtimer base output, and when generic clockevents are enabled performs a second pass for broadcast and per-CPU tick devices. Active hrtimers are printed with an O(N*N) traversal pattern: the code locks the hrtimer base, advances to the next index, copies the timer, unlocks, prints, then repeats so formatting does not hold the base lock.

`sysrq_timer_list_show()` follows the same printing sequence with `m == NULL`, which routes output through `vprintk()`.

## Dependencies
The file depends on procfs, seq_file, hrtimer internals, timerqueue traversal, tick internals, clockevent devices, cpumasks, kallsyms `%ps` formatting, NMI watchdog touching, and user-access/proc support headers.

## Integration Points
- `/proc/timer_list` is created by `init_timer_list_procfs()` with mode `0400`.
- SysRq code can call `sysrq_timer_list_show()` for emergency diagnostics.
- Tick and hrtimer internals provide `hrtimer_bases`, `tick_get_tick_sched()`, `tick_get_device()`, broadcast masks, and wakeup-device queries.

## Risks
- The active timer listing is intentionally approximate because timers can change while the dump is being produced; copied timer data may already be stale by print time.
- The O(N*N) traversal avoids printing under lock but can be expensive on systems with many active timers.
- Diagnostic `%ps` symbol output depends on kallsyms availability and kernel pointer exposure policy.
- SysRq console dumping can produce large output on high-CPU-count systems.

## Test/Build Signals
- Build with `CONFIG_PROC_FS` to create `/proc/timer_list` and with `CONFIG_GENERIC_CLOCKEVENTS`, `CONFIG_HIGH_RES_TIMERS`, `CONFIG_TICK_ONESHOT`, and broadcast options for fuller output coverage.
- Runtime checks should read `/proc/timer_list` while timers are active, verify no lockdep splats, confirm NMI watchdog is touched during long dumps, and test SysRq output on multi-CPU systems.
