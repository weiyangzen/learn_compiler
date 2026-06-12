# Research: sources/linux/arch/xtensa/kernel/mcount.S

## Purpose
- Implements Xtensa's low-level function-tracing entry stub used by `-pg` / ftrace instrumentation.

## Important APIs/Data Structures
- Exported symbols `_mcount` and `ftrace_stub`.

## Control Flow
- `_mcount` quickly checks whether `ftrace_trace_function` still points at `ftrace_stub`; if so it returns immediately with minimal overhead.
- Otherwise it reconstructs the caller and callsite addresses according to the active ABI, preserves the required call-clobbered registers, and calls the tracing function pointer.

## Dependencies
- Depends on `asm/ftrace.h` and ABI helper macros from `asm/asmmacro.h`.

## Integration Points
- Used by the function-tracing infrastructure and the runtime ftrace enable/disable logic.

## Risks
- The ABI conventions differ sharply between windowed and call0 builds; any register-preservation bug here destabilizes traced kernels system-wide.

## Test/Build Signals
- Build signal is successful assembly when function tracing is enabled.
- Runtime signals are correct trace callbacks and no corruption of argument registers in traced functions.
