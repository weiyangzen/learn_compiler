# Research: sources/linux/arch/alpha/math-emu/math.c

## Purpose
Emulates Alpha floating-point instructions in software when the hardware path traps or when FP completion is configured as a software service.

## Important APIs/Data Structures
- `alpha_fp_emul_init_module`: function declared in this translation unit and part of the file's primary API surface.
- `alpha_fp_emul_cleanup_module`: function declared in this translation unit and part of the file's primary API surface.
- Macros/constants such as `OPC_PAL`, `OPC_INTA`, `OPC_INTL`, and `OPC_INTS`: they shape the implementation details or calling contract.

## Control Flow
`alpha_fp_emul()` fetches the faulting instruction, decodes register fields, source format, operation, and rounding mode, loads source FP registers, unpacks them through soft-fp helpers, executes arithmetic/compare/convert cases, repacks the result, updates exception state, and returns success, a `SIGFPE` code, or `-1` for illegal instructions. When compiled as a module, init/exit wrappers swap the global emulator function pointers in and out.

## Dependencies
- Header dependencies: `linux/module.h`, `linux/types.h`, `linux/kernel.h`, `linux/sched.h`, `asm/ptrace.h`, and `asm/fpu.h`.
- Local source inclusion: `sfp-util.h`.

## Integration Points
The file is the executable bridge between Alpha FP trap handling and the generic `math-emu/soft-fp.h` implementation. It relies on `fpreg.c` helpers, the current thread IEEE state, and Alpha FP control register access.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- Numeric state handling is correctness-sensitive; mismatched register formats or exception semantics can break user-visible floating-point behavior in ways that are hard to isolate.

## Test/Build Signals
- Module lifecycle hooks are present, so the file participates in load/unload behavior rather than only static linking.
- Source composition signal: the object text is assembled from `sfp-util.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
