# Research: sources/gcc/libphobos/libdruntime/config/mingw/switchcontext.S

## Purpose
This file implements Windows MinGW fiber context switching for x86 and x86_64, including preservation of thread-environment block slots accessed through `FS` or `GS`.

## Important APIs/data structures
- Exported symbol: `fiber_switchContext`.
- 64-bit path saves `RBP`, `RBX`, `R12-R15`, and `GS:0/8/16`.
- 32-bit path saves `EBP`, `EDI`, `ESI`, `EBX`, `FS:0/4/8`, and a scratch `EAX` slot.

## Control flow
- On both architectures, the function saves the current stack state, stores the resulting stack pointer through the caller-provided old-context pointer, switches `SP` to the new context, restores the saved register/TLS state, and returns or jumps into the resumed fiber.
- The 64-bit path pops the resumed instruction pointer into `RCX` and `jmp`s through it instead of using `ret`, matching the saved stack format.

## Dependencies
- Includes `../common/threadasm.S`.
- Depends on MinGW/Windows segment-based TLS conventions rather than the ELF or Mach-O variants used elsewhere.

## Integration points
- Chosen by `DRUNTIME_CPU_X86` plus `DRUNTIME_OS_MINGW` in druntime build logic.
- Preserves Windows per-thread exception/TLS related segment state that normal SysV x86 context-switch code does not touch.

## Risks
- Segment-slot preservation is highly ABI-specific; wrong offsets would corrupt thread-local runtime state.
- The saved stack layout differs between 32-bit and 64-bit paths, so higher-level fiber bootstrap code must match the active architecture exactly.
- There is minimal unwind metadata compared with some non-Windows ports.

## Test/build signals
- Build signal is platform selection: this file replaces the generic x86 switcher only on MinGW.
- Explicit `.def` metadata indicates COFF/Windows assembler expectations.
