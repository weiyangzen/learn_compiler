# Research: sources/linux/arch/arm/mach-highbank/system.c

## Purpose
- This file implements low-level power-management or system-control logic for Calxeda Highbank platforms.
- It coordinates the hardware blocks that gate clocks, memory, interrupts, reset, or CPU power states during idle, suspend, restart, or hotplug sequences.

## Important APIs/Data Structures
- Key functions include `highbank_restart`.
- Important local data definitions include `reboot_mode`.

## Control Flow
- The runtime flow centers on `highbank_restart` and the registration or callback sites that invoke it from the machine framework.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/io.h>, <asm/proc-fns.h>, <linux/reboot.h>, "core.h", "sysregs.h".
- It relies on Calxeda platform helpers from `core.h` and `sysregs.h`, plus PSCI, AMBA, or mailbox infrastructure where applicable.

## Integration Points
- Integration is mostly through callback registration structures and direct calls from neighboring machine files rather than through user-facing driver APIs.

## Risks
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Calxeda Highbank machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
