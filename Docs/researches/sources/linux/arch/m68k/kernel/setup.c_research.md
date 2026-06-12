# Research: sources/linux/arch/m68k/kernel/setup.c

## Purpose
This is a thin compile-time dispatcher that selects the MMU or no-MMU setup implementation and optionally exports the machine beep callback.

## Important APIs/data structures
Its effective API is the inclusion of either `setup_mm.c` or `setup_no.c` depending on `CONFIG_MMU`. When `CONFIG_INPUT_M68K_BEEP` is enabled it defines and exports `void (*mach_beep)(unsigned int, unsigned int);`.

## Control flow
There is no runtime branching in this file. The preprocessor chooses the setup implementation at build time, so the resulting translation unit contains only the relevant architecture setup code for the configured kernel.

## Dependencies
It depends on the existence of `setup_mm.c`, `setup_no.c`, and optional input-beep support.

## Integration points
This file is the public compilation point for architecture setup; other code refers to `setup_arch()` and related globals without caring which implementation was compiled. The exported `mach_beep` pointer lets platform code or drivers provide board-specific beep behavior.

## Risks
Because the file uses textual inclusion, symbol collisions or subtle differences between the MMU and no-MMU setup bodies can be harder to reason about than separate translation units. The approach is simple but tightly coupled.

## Test/build signals
The main build signal is that exactly one of the setup implementations compiles into the kernel. Runtime validation is successful early boot and, when enabled, correct machine-beep symbol export.
