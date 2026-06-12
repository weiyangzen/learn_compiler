# Research: sources/linux/arch/x86/entry/thunk.S

## Purpose
Defines tiny assembly thunks that save registers before calling selected scheduler helpers, insulating compiler register allocation from inline-assembly-sensitive call sites.

## Important APIs/Data Structures
The file instantiates `THUNK preempt_schedule_thunk, preempt_schedule` and `THUNK preempt_schedule_notrace_thunk, preempt_schedule_notrace`, then exports both symbols. There are no complex data structures; the content is almost entirely macro expansion.

## Control Flow
Each thunk is a minimal wrapper that preserves register expectations and jumps or calls into its target C helper with a stable assembly ABI. The file itself has no branching logic beyond the macro-generated wrapper bodies.

## Dependencies
Depends on `calling.h` and `asm/asm.h` for the `THUNK` macro implementation and symbol annotations. Its targets are scheduler functions defined elsewhere in core kernel code.

## Integration Points
These symbols are exported so low-level x86 code can call preemption helpers through a known-safe wrapper. That matters in contexts where directly naming the C function could perturb calling conventions or compiler code generation.

## Risks
Because the file is tiny, the main risk is macro-contract drift: if the `THUNK` definition or target ABI changes, these wrappers can stop preserving the intended register state. Exporting the wrong symbol names would also break external callers immediately.

## Test/Build Signals
Build signals are successful macro expansion and symbol export. Runtime signals are indirect: preemption and preemption-notrace call sites continue to work from assembly-heavy contexts without register corruption or odd unwind behavior.
