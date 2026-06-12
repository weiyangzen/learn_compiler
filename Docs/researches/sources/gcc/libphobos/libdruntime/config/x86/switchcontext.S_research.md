# Research: sources/gcc/libphobos/libdruntime/config/x86/switchcontext.S

## Purpose
This file implements generic x86 and x86_64 fiber context switching for ELF and Mach-O targets, excluding CET-enabled builds and MinGW-specific Windows handling.

## Important APIs/data structures
- Exported symbol: `fiber_switchContext`.
- Active code paths cover ELF i386, ELF x86_64, Mach-O i386, and Mach-O x86_64.
- Mach-O branches emit custom `__eh_frame` records; ELF branches rely on lighter `.cfi_*` metadata.

## Control flow
- Each implementation saves callee-saved registers and frame pointer, stores the current stack pointer through the old-context pointer, replaces `SP` with the new stack, restores the saved state from that stack, and `ret`s into the resumed fiber.
- Mach-O paths mirror the same runtime flow but add minimal unwind entries describing the function boundary.
- The entire file is disabled when `__CET__` is defined, implying CET builds require a different implementation path.

## Dependencies
- Includes `../common/threadasm.S` and conditionally `<cet.h>` when CET is enabled.
- Depends on target object format (`__ELF__` vs `__MACH__`), architecture macros, and non-ILP32 64-bit x86 conditions.

## Integration points
- Selected by `DRUNTIME_CPU_X86` on non-MinGW targets.
- Supplies the low-level fiber switch primitive used by druntime when `swapcontext` is not chosen.

## Risks
- CET exclusion means another implementation must exist or be selected elsewhere; otherwise CET-enabled x86 targets can lose fiber asm coverage.
- Mach-O unwind metadata is deliberately minimal and may not describe all stack mutations.
- Stack layouts differ between 32-bit and 64-bit code paths and must stay consistent with fiber bootstrap code.

## Test/build signals
- Multiple architecture/object-format branches show broad reuse across Unix-like x86 targets.
- Explicit `__eh_frame` construction on Mach-O is a strong signal that debugger/unwinder behavior is part of the design contract.
