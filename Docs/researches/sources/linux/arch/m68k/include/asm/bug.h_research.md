# Research: sources/linux/arch/m68k/include/asm/bug.h

## Purpose
This header supplies the architecture-specific `BUG()` definition for m68k under selected MMU and debug configurations.

## Important APIs/Data Structures
The only substantive API is the `BUG()` macro. Depending on configuration it prints a verbose `pr_crit` message and either executes `__builtin_trap()` or, on Sun3 verbose builds, falls back to `panic("BUG!")`. It also defines `HAVE_ARCH_BUG` when the local implementation is active.

## Control Flow
Control flow is compile-time gated by `CONFIG_MMU`, `CONFIG_BUG`, `CONFIG_DEBUG_BUGVERBOSE`, and `CONFIG_SUN3`. At runtime, invoking `BUG()` either logs and traps immediately or logs and panics.

## Dependencies
It relies on core kernel logging/panic facilities and `asm-generic/bug.h`, which provides the rest of the bug infrastructure.

## Integration Points
This file plugs into the generic Linux `BUG()` contract while accounting for m68k and Sun3-specific limitations.

## Risks
Because behavior changes by configuration, debugging assumptions can differ between builds. The trap-vs-panic split on Sun3 is particularly important for platform-specific failure handling.

## Test/Build Signals
The signal is mostly compile-time coverage across Kconfig combinations. Runtime behavior is only validated indirectly when fatal assertions are hit.
