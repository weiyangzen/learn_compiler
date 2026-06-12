# Research: sources/linux/arch/alpha/lib/dbg_stackcheck.S

## Purpose
Implements a debugging `_mcount` that verifies the kernel stack has not overflowed past the task stack boundary.

## Important APIs/Data Structures
- Global function: `_mcount`.
- Uses `TASK_SIZE` from `asm/asm-offsets.h`.

## Control Flow
On every `_mcount` entry, the routine computes the stack limit from the current task pointer and compares the live stack pointer against it. If the stack pointer is still within range, it returns. Otherwise it deliberately faults by storing to `-8($31)` and loops.

## Dependencies
- Generated Alpha asm offsets for task/stack layout.

## Integration Points
- Used in debug/profiling builds as a stack-overflow detector wired through `_mcount`.

## Risks
- Very intrusive in instrumented kernels and unsuitable for production.
- Correctness depends on task/stack offset definitions staying aligned with the rest of the kernel.

## Test/Build Signals
- Build success resolves `_mcount` and `TASK_SIZE`.
- Runtime signal is an immediate oops on stack overflow.
