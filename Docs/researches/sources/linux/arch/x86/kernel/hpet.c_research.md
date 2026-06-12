# Research: sources/linux/arch/x86/kernel/hpet.c

## Purpose
Implements x86 High Precision Event Timer support as a clocksource, legacy or per-CPU clockevent source, MSI-delivered timer source, and optional RTC emulation backend. It detects the hardware, validates whether it is usable, sanitizes channel configuration, and integrates HPET with IRQ, hotplug, and `/dev/hpet` infrastructure.

## Important APIs/Data Structures
- Core data structures `struct hpet_base` and `struct hpet_channel` track discovered channels, mode assignment, IRQ routing, and clockevent instances.
- `hpet_enable()` is the early hardware bring-up path that maps MMIO, validates the block, sanitizes configuration, starts the counter, registers the clocksource, and optionally installs the legacy clockevent.
- `hpet_late_init()` reserves device/clockevent channels, sets up MSI-capable per-CPU clockevents, and registers CPU hotplug callbacks.
- Clockevent methods such as `hpet_clkevt_set_state_periodic()`, `hpet_clkevt_set_state_oneshot()`, and `hpet_clkevt_set_next_event()` implement the timer programming policy.
- Optional RTC emulation entry points like `hpet_rtc_timer_init()`, `hpet_set_periodic_freq()`, and `hpet_rtc_interrupt()` emulate periodic, update, and alarm RTC interrupts when HPET legacy replacement steals the RTC line.

## Control Flow
Boot-time enablement first checks command-line and platform capability gates, then maps the HPET MMIO space, waits for a sane config register, validates the advertised period, computes frequency, allocates per-channel metadata, sanitizes the global and per-channel configuration, verifies that the main counter is actually advancing, and registers the HPET clocksource. If legacy replacement is supported, channel 0 becomes the initial global clockevent and optionally channel 1 is reserved for RTC emulation. Later, `hpet_late_init()` runs after PCI/MSI infrastructure is ready, reserves a `/dev/hpet` channel, provisions MSI-backed per-CPU clockevents where possible, and wires hotplug callbacks. Runtime event programming either uses legacy channel programming or MSI delivery, while RTC emulation keeps rearming channel 1 in one-shot mode and synthesizes RTC-style flags for a registered handler.

## Dependencies
Depends on ACPI-provided HPET physical address discovery, generic clocksource/clockevents infrastructure, IRQ domains and MSI hierarchy on LAPIC systems, APIC/hotplug plumbing, CPUID/MSR helpers for platform quirks, and optional `/dev/hpet` and RTC support.

## Integration Points
This file connects the HPET block to nearly every x86 timing surface: generic timekeeping, per-CPU timer interrupts, user-visible HPET device reservation, and RTC interrupt emulation. Other time code checks `is_hpet_enabled()` and `global_clock_event` to decide whether HPET displaced PIT-based legacy timing.

## Risks
The file documents that HPET hardware is erratic across platforms, so programming races, stale comparator reads, PC10 counter stoppage, and buggy legacy/periodic semantics are all first-class concerns. Misdetecting a broken HPET can leave the system with missed timer interrupts or an unstable clocksource.

## Test/Build Signals
Build signals are successful compilation with and without MSI, `/dev/hpet`, and RTC emulation support. Runtime signals include `hpet:` boot logs, a registered `clocksource_hpet`, correct clockevent registration or deliberate fallback, and warnings when config/counter validation or RTC interrupt emulation detects hardware problems.
