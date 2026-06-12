# Research: sources/linux/arch/x86/kernel/nmi.c

## Purpose
This file is the core x86 NMI dispatcher. It owns handler registration, the raw `exc_nmi`/FRED entry paths, nested-NMI state tracking, external NMI reason decoding, and emergency override handling used by crash/reboot code.

## Important APIs/Data Structures
`struct nmi_desc` holds a per-NMI-type handler list plus an emergency handler. `struct nmi_stats` tracks per-CPU accounting and stall-detection state. Exported entry points include `__register_nmi_handler()`, `unregister_nmi_handler()`, `set_emergency_nmi_handler()`, `stop_nmi()`, `restart_nmi()`, and `local_touch_nmi()`. `exc_nmi` and `DEFINE_FREDENTRY_NMI(exc_nmi)` are the real hardware entry points.

## Control Flow
`exc_nmi` handles SEV-ES completion, rejects offline CPUs, serializes nesting with per-CPU `nmi_state`, saves CR2/DR7, enters generic irq/NMI state, and calls `default_do_nmi()`. `default_do_nmi()` first lets microcode handlers run, then dispatches `NMI_LOCAL`, then decodes external reason bits under `nmi_reason_lock`, and finally falls back to `unknown_nmi_error()` with back-to-back/swallowed-NMI heuristics. Nested/latching behavior is implemented by `NMI_NOT_RUNNING`/`NMI_EXECUTING`/`NMI_LATCHED`.

## Dependencies
It depends on generic NMI infrastructure, `irqentry_*`, per-CPU state, debugfs, tracepoints, `x86_platform.get_nmi_reason()`, microcode helpers, SEV/FRED entry helpers, and reboot/crash callbacks such as `run_crash_ipi_callback()`.

## Integration Points
Perf, watchdog, KVM, crash shutdown, and other low-level subsystems plug in via `register_nmi_handler()`. `setup.c` exposes related panic knobs through sysctl, and `reboot.c` installs an emergency local-NMI handler for crash shootdown. `nmi_selftest.c` exercises the registration and local-IPI path.

## Risks
This code is highly timing-sensitive. Edge-triggered NMIs can be lost, so the swallow/back-to-back logic may hide real unknown NMIs. Nested-NMI state, CR2 restore, and DR7 save/restore must remain exact or debugging/page-fault state can corrupt. The external reason port is serialized by a raw spinlock and can deadlock with panic-time peers without the crash callback escape hatch.

## Test/Build Signals
`CONFIG_NMI_CHECK_CPU` enables extra sequencing/stall diagnostics. Debugfs exposes `nmi_longest_ns`, tracepoints expose handler duration, and `nmi_selftest()` provides the direct boot-time validation path.
