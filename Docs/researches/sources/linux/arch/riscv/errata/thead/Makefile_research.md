# Research: sources/linux/arch/riscv/errata/thead/Makefile

## Purpose
This Makefile applies special build constraints to the T-Head errata object, especially for early-boot alternative patching.

## Important APIs/data structures
Under `CONFIG_RISCV_ALTERNATIVE_EARLY` it sets `CFLAGS_errata.o := -mcmodel=medany`, strips ftrace instrumentation with `CFLAGS_REMOVE_errata.o = $(CC_FLAGS_FTRACE)` when needed, and disables KASAN instrumentation via `KASAN_SANITIZE_errata.o := n`. It always builds `errata.o`.

## Control flow
The logic is purely build-time: adjust instrumentation and addressing constraints, then compile the local errata object.

## Dependencies
It depends on `CONFIG_RISCV_ALTERNATIVE_EARLY`, `CONFIG_FTRACE`, `CONFIG_KASAN`, and the local `errata.c` that is not part of this work item but is expected by the Makefile.

## Integration points
This file ensures the T-Head errata implementation remains callable during very early boot without depending on tracing or sanitizer infrastructure that is not safe yet.

## Risks
Early boot errata code cannot tolerate injected instrumentation. If these exclusions are removed, the resulting object may call unavailable runtime helpers or use address modes that fail before the kernel is fully relocated.

## Test/build signals
Signals include successful T-Head errata builds under early-alternative, ftrace, and KASAN-enabled configurations and correct early boot behavior on affected SoCs.
