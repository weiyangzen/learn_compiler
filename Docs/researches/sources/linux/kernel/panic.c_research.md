# Research: sources/linux/kernel/panic.c

## Purpose
`panic.c` implements kernel panic, oops, warning, taint, panic sysctl/sysfs, and crash-handling glue. It coordinates console output, CPU shutdown, panic notifiers, crash kernels, taint reporting, WARN handling, and final reboot/halt loops.

## Important APIs/Data Structures
- Panic controls: `panic_timeout`, `panic_print`, `panic_on_oops`, `panic_on_warn`, `panic_on_taint`, `warn_limit`, `crash_kexec_post_notifiers`, and `panic_console_replay`.
- `panic_notifier_list` is an atomic notifier chain for panic handlers.
- `panic_cpu` and `panic_redirect_cpu` serialize panic ownership and optional panic redirection.
- Core APIs: `panic_try_start()`, `panic_reset()`, `panic_in_progress()`, `panic_on_this_cpu()`, `panic_on_other_cpu()`, `nmi_panic()`, `vpanic()`, and `panic()`.
- Taint APIs: `taint_flags`, `print_tainted()`, `print_tainted_verbose()`, `test_taint()`, `get_taint()`, and `add_taint()`.
- Oops/WARN APIs: `oops_enter()`, `oops_exit()`, `oops_may_print()`, `__warn()`, `warn_slowpath_fmt()`, and `__warn_printk()`.

## Control Flow
`vpanic()` disables interrupts/preemption, optionally redirects panic handling to a configured CPU, atomically claims panic ownership, makes console output verbose, formats and prints the panic message, dumps the stack when appropriate, gives kgdb a chance to run, optionally enters crash-kexec before notifiers, stops other CPUs, runs panic notifiers, dumps requested system information and kmsg, optionally enters crash-kexec after notifiers, flushes consoles, delays/reboots according to `panic_timeout`, and finally loops forever while blinking/touching watchdogs. Oops entry disables tracing/lock debugging and can trigger all-CPU backtraces; oops exit prints an end marker and dumps kmsg. WARN handling prints location, modules, registers/stack, checks panic-on-warn and warn-limit policy, reports trace events, and taints the kernel.

## Dependencies
- Console, printk, kmsg dump, kgdb, kexec, SMP stop, NMI backtrace, sysrq, sysctl, sysfs, debugfs, lockdep, ftrace, and scheduler debugging infrastructure.
- `linux/notifier.h` and `linux/panic_notifier.h` provide panic notifier integration.
- `linux/sys_info.h` parses and emits `panic_sys_info` output.
- Architecture hooks can override `panic_smp_self_stop()`, `nmi_panic_self_stop()`, `crash_smp_send_stop()`, and `panic_smp_redirect_cpu()`.

## Integration Points
- Kernel-wide `panic()` and WARN/OOPS paths converge here.
- `/proc/sys/kernel/*`, core parameters, and early parameters control panic behavior.
- Panic notifiers allow drivers/subsystems to add crash-time collection.
- Crash kernel and kdump behavior depend on the `crash_kexec_post_notifiers` ordering choice.

## Risks
- Panic context is fragile: locks, consoles, notifier callbacks, and kdump can all be unreliable after severe corruption.
- Running panic notifiers before kdump can collect more data but may reduce crash-kernel reliability.
- `panic_on_taint_nousertaint` intentionally rejects user-driven taint writes that would trigger panic.
- This source includes duplicated comment text and a duplicated `seq_buf` comment line in the shown subset; the main build-sensitive content should be checked by compilation.

## Test/Build Signals
- Build coverage should include SMP/non-SMP, crash dump, stack protector, sysctl, sysfs, debugfs, and BUG configurations.
- Runtime signals include correct sysctl registration, warn-count sysfs output, debugfs `clear_warn_once`, taint strings, and expected panic ordering in crash tests.
- Fault-injection tests can validate `panic_on_warn`, `warn_limit`, `panic_on_taint`, NMI panic arbitration, and panic timeout reboot behavior.
