# Research: sources/linux/kernel/printk/printk.c

## Purpose
`printk.c` is the main kernel logging and console-routing implementation. It stores printk records in the ringbuffer, exposes syslog and `/dev/kmsg` readers/writers, formats records for consoles and userspace, manages console registration and command-line selection, coordinates legacy and nbcon flushing, handles panic/suspend/replay behavior, and exposes kmsg dump and CPU synchronization helpers.

## Important APIs/Data Structures
- `console_printk[]` stores console, default message, minimum, and default console loglevels.
- `console_list`, `console_mutex`, `console_sem`, and `console_srcu` protect registered consoles, legacy printing, and lockless console iteration.
- `struct console_cmdline console_cmdline[MAX_CMDLINECONSOLES]` stores parsed console preferences.
- `struct printk_ringbuffer *prb` points to the active static or dynamic printk ringbuffer.
- `struct latched_seq clear_seq` tracks the first record after the last clear operation for lockless readers.
- `struct devkmsg_user` stores per-open `/dev/kmsg` read sequence, ratelimit state, lock, and formatting buffers.
- `vprintk_store()` formats and reserves records in the ringbuffer.
- `vprintk_emit()`, `vprintk_default()`, `_printk()`, `vprintk_deferred()`, and `_printk_deferred()` are the main logging entry points.
- `printk_get_next_message()` reads and formats a record for console, nbcon, or `/dev/kmsg` output.
- `register_console()`, `unregister_console()`, `console_lock()`, `console_unlock()`, `console_suspend_all()`, and `console_resume_all()` manage console lifecycle and output gating.
- `kmsg_dump_register()`, `kmsg_dump_desc()`, `kmsg_dump_get_line()`, and `kmsg_dump_get_buffer()` serve crash/oops dump consumers.

## Control Flow
The common printk path enters `vprintk_emit()`, drops messages that should not be printed after panic, computes current flush options, optionally converts scheduler-context printing to deferred output, delays if configured, and calls `vprintk_store()`. `vprintk_store()` disables IRQs, tracks recursion, timestamps the message, parses level and continuation prefixes, reserves a ringbuffer record, formats text, fills metadata, and commits or final-commits the record. After storage, `vprintk_emit()` flushes through nbcon atomic callbacks, wakes nbcon kthreads, directly drives legacy console unlock flushing, defers legacy output, or wakes readers according to the selected flush type.

Userspace reads through syslog or `/dev/kmsg` by formatting ringbuffer records with syslog prefixes, timestamps, caller IDs, and optional extended metadata. Console output uses `console_flush_all()` and `console_emit_next_record()` for legacy consoles, or delegates nbcon records to `nbcon_legacy_emit_next_record()` when nbcon cannot use atomic/threaded paths. Console registration parses command-line preferences, enables matching consoles, assigns starting sequences, updates global console-type flags, handles boot-console replacement, and starts or stops printer kthreads.

## Dependencies
- Includes many core kernel facilities: console, tty, module parameters, syscalls, security, memblock, vmcore info, ratelimit, kmsg dump, syslog, CPU hotplug, SRCU/RCU lists, polling, irq_work, scheduler clock/debug, panic, and user access.
- Uses `printk_ringbuffer.h` for all record allocation, reading, iteration, and sequence operations.
- Uses `console_cmdline.h` and `braille.h` for console command-line parsing and braille console integration.
- Uses `internal.h` for shared constants, nbcon APIs, flush policy, and buffer/message types.

## Integration Points
- Provides exported printk symbols and console APIs used by the rest of the kernel.
- `/dev/kmsg` uses `kmsg_fops` for user-space injection and reading.
- `sys_syslog()` and `do_syslog()` implement traditional syslog actions.
- Console drivers integrate through `register_console()`, callbacks in `struct console`, and suspend/resume helpers.
- nbcon integration is coordinated through allocation/free, sequence handling, panic flushing, kthread readiness, and flush-type selection.
- Crash dumpers consume ringbuffer records via the kmsg dump registration and iterator APIs.
- VMCORE info exports ringbuffer symbols and field offsets so crash tools can recover dmesg from vmcores.

## Risks
- This file is concurrency dense: semaphore, mutex, SRCU, RCU, irq_work, wait queues, atomic state, panic CPU rules, and recursion tracking all interact.
- Ringbuffer migration during early boot must avoid losing records while switching from static to dynamic buffers.
- Console output may happen in atomic, scheduler, panic, suspend, boot, or normal task contexts, each with different locking and callback constraints.
- Userspace ABI details for `/dev/kmsg` and syslog output are stable contracts and must be changed carefully.
- Console registration can race with printing; SRCU synchronization and device locks are critical around list and flag changes.
- Panic handling intentionally bypasses normal locking in some paths, so safety depends on strict sequencing between nbcon and legacy consoles.

## Test/Build Signals
- Builds should cover both `CONFIG_PRINTK=y` and disabled-printk stubs, plus `CONFIG_PRINTK_CALLER`, `CONFIG_PRINTK_EXECUTION_CTX`, `CONFIG_PREEMPT_RT`, `CONFIG_SYSCTL`, and `CONFIG_VMCORE_INFO` variants.
- Runtime signals include working `_printk()` output, readable `/dev/kmsg`, functioning `syslog(2)` actions, and correct console loglevel filtering.
- Boot tests should verify `console=`, `console_msg_format=`, `log_buf_len=`, `ignore_loglevel`, `keep_bootcon`, and suspend/resume parameters.
- Console hotplug and registration tests should cover boot console replacement, nbcon registration, legacy registration, and unregister cleanup.
- Panic/oops tests should exercise `console_flush_on_panic()`, kmsg dumpers, and nbcon/legacy coordination.
