# Research: sources/linux/arch/sparc/kernel/nmi.c

## Purpose
This file implements pseudo-NMI and hard-lockup watchdog support for sparc64. Because the architecture lacks a true NMI, it repurposes profiling-counter overflow interrupts at level 15 to behave like an NMI watchdog source.

## Important APIs and Data Structures
- Global state: `nmi_active`, `nmi_hz`, `panic_on_timeout`, `nmi_init_done`, and per-CPU `wd_enabled`, `last_irq_sum`, `alert_counter`, `nmi_touch`.
- Main interrupt entry: `perfctr_irq()`.
- Watchdog control: `start_nmi_watchdog()`, `stop_nmi_watchdog()`, `nmi_adjust_hz()`, `watchdog_hardlockup_enable()`, `watchdog_hardlockup_disable()`.
- Initialization and validation: `nmi_init()`, `check_nmi_watchdog()`, `report_broken_nmi()`, and reboot notifier registration.

## Control Flow
`nmi_init()` starts the watchdog on all CPUs and then calls `check_nmi_watchdog()` to verify that NMI counts advance. Broken CPUs have `wd_enabled` cleared and decrement the global active count; total failure drives `nmi_active` to `-1`, disabling future enable/disable requests.

At runtime, `perfctr_irq()` clears the soft interrupt, increments the per-CPU NMI count, enters NMI context, switches to the hardirq stack using `kstack.h`, and tries `notify_die(DIE_NMI, ...)`. If nobody fully handles the event, it disables the PCR NMI source temporarily, checks whether normal IRQ counters are advancing, and after `30 * nmi_hz` stagnant samples calls `die_nmi()`. If the watchdog remains enabled, it reloads PIC/PCR state before returning.

## Dependencies
- SPARC performance-counter control through `pcr_ops`.
- Trap/die notifier integration through `notify_die()`.
- Hardirq stack switching helpers from `kstack.h`.
- Generic NMI and reboot-notifier infrastructure.

## Integration Points
- Exports `nmi_active`, `arch_touch_nmi_watchdog()`, and `nmi_adjust_hz()` for generic watchdog and profiling infrastructure.
- Interacts with the hard lockup detector through `watchdog_hardlockup_enable()` and `watchdog_hardlockup_disable()`.

## Risks
- This is not a hardware NMI; it still depends on profiling interrupt delivery, so certain system states can prevent it from firing.
- Stack switching and PCR/PIC programming happen in a high-priority interrupt path and must remain exact.
- Global `nmi_active` semantics are overloaded (`>0`, `0`, `<0`), so callers must interpret it carefully.

## Test/Build Signals
- Initialization is through `nmi_init()` and boot parameter parsing via `__setup("nmi_watchdog=")`.
- Runtime log output from `check_nmi_watchdog()` is the main self-test path.
- The file exports several symbols, signaling reuse by generic watchdog code.
