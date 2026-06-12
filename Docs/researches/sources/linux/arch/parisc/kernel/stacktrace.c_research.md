# Research: sources/linux/arch/parisc/kernel/stacktrace.c

## Purpose
Adapts the PARISC unwind engine to the generic stacktrace API.

## Important APIs/Data Structures
- Key data structures: `struct pt_regs`, `struct unwind_frame_info`, `struct task_struct`.

## Control Flow
The implementation is organized around the local helpers. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/stacktrace.h>`, `<asm/unwind.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- `arch_stack_walk_reliable()` always returns success after the walk, even though unwind quality still depends on unwind-table coverage and fallback heuristics.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
