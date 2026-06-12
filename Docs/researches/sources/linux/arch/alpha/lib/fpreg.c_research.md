# Research: sources/linux/arch/alpha/lib/fpreg.c

## Purpose
Implements Alpha floating-point register access helpers for full-width and single-precision register views.

## Important APIs/Data Structures
- Macros/constants such as `STT`, `LDT`, `STS`, and `LDS`: they shape the implementation details or calling contract.
- Exported symbols `alpha_read_fp_reg`, `alpha_write_fp_reg`, `alpha_read_fp_reg_s`, and `alpha_write_fp_reg_s`: visible integration points for the rest of the kernel.

## Control Flow
Each exported helper disables preemption, addresses the current thread context, performs the register transfer with inline assembly selected by register number, and then restores the execution state. The single-precision accessors use the same backing registers but expose the format expected by soft-fp code.

## Dependencies
- Header dependencies: `linux/compiler.h`, `linux/export.h`, `linux/preempt.h`, `asm/fpu.h`, and `asm/thread_info.h`.
- Configuration coupling: `CONFIG_ALPHA_EV6` and `CONFIG_ALPHA_EV67`.

## Integration Points
These helpers are exported because the Alpha FP emulator and other Alpha-specific low-level code cannot safely use the floating-point register file directly from ordinary C control flow.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- Numeric state handling is correctness-sensitive; mismatched register formats or exception semantics can break user-visible floating-point behavior in ways that are hard to isolate.

## Test/Build Signals
- Export visibility: `alpha_read_fp_reg`, `alpha_write_fp_reg`, `alpha_read_fp_reg_s`, and `alpha_write_fp_reg_s`.
- Compile-time variability is visible through `CONFIG_ALPHA_EV6` and `CONFIG_ALPHA_EV67`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
