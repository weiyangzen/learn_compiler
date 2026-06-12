# Research: sources/linux/arch/arm/mach-gemini/board-dt.c

## Purpose
- This file is the top-level Device Tree machine registration point for Cortina Gemini support.
- It usually defines compatibility strings and ties them to the arch-level callbacks that the ARM machine framework invokes during early boot.

## Important APIs/Data Structures
- Key functions include `gemini_map_io`, `gemini_idle`, `gemini_init_machine`.
- Important local data definitions include `map_desc`, `gemini_map_io`.

## Control Flow
- The file culminates in `DT_MACHINE_START(GEMINI_DT, "Gemini (Device Tree)")`, which registers the machine hooks that the ARM core invokes during boot.
- The runtime path is organized around helpers such as `gemini_map_io`, `gemini_idle`, and `gemini_init_machine`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/kernel.h>, <linux/init.h>, <linux/io.h>, <asm/mach/arch.h>, <asm/mach/map.h>, <asm/system_misc.h>, <asm/proc-fns.h>.
- It is coupled to the rest of the `mach-gemini` directory through local headers, exported symbols, and machine-specific Kconfig/Makefile selections.

## Integration Points
- Its main integration point is the ARM machine descriptor table, which ties these callbacks into the architecture boot path for matching Device Tree compatibles.

## Risks
- This file participates in low-level Cortina Gemini platform setup, so regressions tend to appear early and can affect the whole machine rather than one driver.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Cortina Gemini machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
