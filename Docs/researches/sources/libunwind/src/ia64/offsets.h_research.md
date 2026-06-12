# Research: sources/libunwind/src/ia64/offsets.h

## Purpose
- This header defines hard-coded IA-64 Linux signal-context and interruption-frame offsets used by the backend when interpreting signal trampolines, interruption frames, and saved kernel register layouts.
- It isolates raw layout constants from the logic that consumes them.

## Important APIs/Data Structures
- The file exports offset macros for Linux signal context (`LINUX_SC_*`), old interruption frames (`LINUX_OLD_PT_*`), modern interruption frames (`LINUX_PT_*`), and the `LINUX_SIGFRAME_ARG2_OFF` helper.
- It also defines `LINUX_PT_P_NONSYS`, the predicate-bit index used to distinguish syscall-related and non-syscall interruption handling.

## Control Flow
- There is no runtime control flow here; the header is purely a table of numeric constants.
- The constants are consumed by stepping, scratch-register mapping, signal-frame fixes, and resume logic to synthesize correct locations into saved OS structures.

## Dependencies
- The header depends conceptually on the exact Linux IA-64 `sigcontext` and `pt_regs` layouts it encodes.
- Several backend source files assume these numbers are correct without additional structural validation, so the header serves as a hard ABI contract.

## Integration Points
- Files such as `Gregs.c`, `Gstep.c`, `Gresume.c`, and some assembly helpers include this header to avoid scattering raw offsets through their logic.
- It is part of the backend's OS-port boundary: any kernel or libc layout drift must be reflected here before the rest of the code can remain correct.

## Risks
- The constants can become stale if the underlying kernel or libc structures change, and there is no compile-time type checking to catch that drift.
- Because the values are reused across multiple control paths, one wrong offset can break stepping, register access, and signal resume simultaneously.

## Test/Build Signals
- The build signal is simply successful inclusion from both C and assembly sources.
- The meaningful runtime signal is correct behavior when unwinding through Linux signal or interruption frames, since those cases depend directly on these offsets.
