# Research: sources/linux/arch/x86/lib/atomic64_32.c

## Purpose
Acts as the 32-bit x86 glue layer that instantiates generic atomic64 support with x86-specific symbol-export behavior.

## Important APIs/Data Structures
- Defines `ATOMIC64_EXPORT` as `EXPORT_SYMBOL` before including `<linux/atomic.h>`.
- The actual atomic64 APIs and data structures come from the generic atomic header templates expanded by this include pattern.

## Control Flow
- There is no local executable logic; the file exists so the generic atomic implementation emits exported 64-bit atomic helpers for 32-bit x86 builds.

## Dependencies
- Includes `<linux/export.h>` and `<linux/atomic.h>`.
- Relies on assembly helpers selected elsewhere (`atomic64_cx8_32.S`, optionally `atomic64_386_32.S`) to provide backend primitives.

## Integration Points
- Built only on `CONFIG_X86_32` via `arch/x86/lib/Makefile`.
- Bridges generic atomic APIs to x86-specific low-level implementations and export policy.

## Risks
- Because behavior is mostly include-driven, backend symbol mismatches can fail late at link time.
- Any change to the generic atomic include contract can alter what this file emits without obvious local diff.

## Test/Build Signals
- Presence in `obj-y += atomic64_32.o` for 32-bit builds is the primary build signal.
- Link success against the 32-bit atomic assembly backends is the practical validation.
