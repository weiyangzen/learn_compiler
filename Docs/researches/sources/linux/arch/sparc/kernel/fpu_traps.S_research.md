# Research: sources/linux/arch/sparc/kernel/fpu_traps.S

## Purpose
Handles SPARC64 floating-point disabled and floating-point trap cases in assembly. It restores lazy-saved FP state, supports special fitos emulation checks, and bounces complex cases into C handlers.

## Important APIs/Data Structures
- Main entry points are `do_fpdis`, `fp_other_bounce`, and `do_fpother_check_fitos`.
- Uses thread-info fields such as `TI_FPSAVED`, `TI_FPREGS`, `TI_GSR`, and `TI_XFSR`.
- Touches privileged state bits `TSTATE_PEF`, `FPRS_FEF`, `FPRS_DL`, and `FPRS_DU`.

## Control Flow
- `do_fpdis` first detects legal enabled states, otherwise restores the current thread’s saved FP/GSR/FSR image and reenables FP access before `retry`.
- Depending on saved lower/upper FP halves, it either zero-initializes unused registers or block-loads the saved halves from thread storage, temporarily switching to kernel secondary context.
- `fp_other_bounce` and `do_fpother_check_fitos` package full FP exception handling into calls like `do_fpother()`, while the fitos path detects a narrow unfinished-op pattern and emulates it inline.

## Dependencies
- Depends on trap-entry conventions, thread-info layout, MMU context registers, and C handlers declared in `entry.h`.
- Uses sun4v patch sections to swap ASI register accesses where needed.

## Integration Points
- Implements the lazy FPU restore path used by SPARC64 tasks.
- Hands off unsupported or non-fast-path FP exceptions to generic trap C code.

## Risks
- This code manipulates live FP state, context registers, and trap state directly; errors can silently corrupt user floating-point data.
- The fitos optimization is instruction-pattern-specific and sensitive to decode assumptions.

## Test/Build Signals
- Build signal is successful assembly with thread-info offsets and patch sections.
- Runtime signals include correct lazy FPU restore, preserved FP register contents across context switches, and clean handling of FP traps/emulation cases.
