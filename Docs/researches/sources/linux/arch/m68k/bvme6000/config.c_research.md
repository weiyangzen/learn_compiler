# Research: sources/linux/arch/m68k/bvme6000/config.c

## Purpose
This file is the core BVME4000/BVME6000 machine setup layer. It parses boot records, installs machine callbacks in `machdep`, initializes the PIT and RTC-backed scheduler clock, sets interrupt vectors, and provides board reset and model-identification logic.

## Important APIs/Data Structures
- `bvme6000_parse_bootinfo()`: accepts `BI_VME_TYPE` boot records and rejects others.
- `config_bvme6000()`: main machine configuration entry point that sets `mach_sched_init`, `mach_init_IRQ`, `mach_hwclk`, `mach_reset`, and `mach_get_model`.
- `bvme6000_reset()`: watchdog-based reset loop.
- `bvme6000_sched_init()`: configures RTC timer 1, registers `bvme6000_clk`, and installs timer and abort interrupts.
- `bvme6000_clk`: `struct clocksource` backed by `bvme6000_read_clk()`.
- `bvme6000_abort_int()`: restores selected monitor vectors after the ABORT switch fires.
- `clk_total` and `clk_offset`: software accumulators layered over the RTC timer waveform.

## Control Flow
Machine bring-up enters through `config_bvme6000()`, which infers the board type when bootloader metadata is absent, installs the board-specific machdep hooks, prints controller status, programs PIT port registers, and disables snooping. Timer setup is deferred to `bvme6000_sched_init()`: it requests the RTC interrupt, programs timer 1 into periodic mode, enables the INTR pin route, registers the clocksource, and then requests the ABORT interrupt. Runtime ticks land in `bvme6000_timer_int()`, which acknowledges the RTC, advances `clk_total`, clears `clk_offset`, and calls `legacy_timer_tick(1)`. `bvme6000_read_clk()` repeatedly samples timer state until the RTC interrupt status, PIT output phase, and latched count look self-consistent, then reconstructs elapsed cycles within the jiffy.

## Dependencies
The file depends on VME bootinfo records, BVME hardware register layouts from `<asm/bvme6000hw.h>`, generic m68k machdep hooks, and kernel IRQ/clocksource APIs. It also expects the RTC calendar helper `bvme6000_hwclk()` to be supplied by `rtc.c`.

## Integration Points
This file is the handoff point between generic m68k startup and the BVME board. Other code reaches it through `config_bvme6000()`, `mach_sched_init`, and `mach_hwclk`. The ABORT handler also integrates with external firmware/debugger vectors by copying selected entries from ROM space at `0xf8000000`.

## Risks
The clocksource reader is defensive because the RTC chip can return inconsistent timer values near rollover; if those hardware quirks worsen, timekeeping can still jitter. Reset intentionally spins forever after enabling the watchdog, so any failure in watchdog delivery leaves the CPU hung. The ABORT path writes directly into the live vector table and assumes the ROM vector layout matches expectations.

## Test/Build Signals
- Built unconditionally by the BVME Makefile.
- Runtime signals include the boot log line about system-controller configuration, successful timer and abort IRQ registration, and a registered `"rtc"` clocksource.
- There are no direct tests; validation is board boot, stable scheduling ticks, ABORT switch behavior, and correct reset/watchdog operation.
