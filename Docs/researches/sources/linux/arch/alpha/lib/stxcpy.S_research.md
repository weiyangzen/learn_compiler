# Research: sources/linux/arch/alpha/lib/stxcpy.S

## Purpose
Implements the internal Alpha assembly helper `__stxcpy` used by higher-level string or arithmetic routines.

## Important APIs/Data Structures
- `__stxcpy`: primary assembly symbol provided or referenced by this file.
- Local labels such as `stxcpy_aligned`, `$a_loop`, and `$a_eos`: structure the alignment, loop, and exit subpaths inside the hand-written assembly.
- Header dependencies `asm/regdef.h`: provide register aliases, export macros, or ABI definitions used by the assembly.

## Control Flow
The runtime path starts at `__stxcpy` and then branches through local labels such as `$a_loop`, `$a_eos`, `$u_head`, `$u_loop`, `$u_eos`, and `$u_late_head_exit`. Those labels split the work into alignment handling, main copy/search loops, end-of-string or end-of-count detection, and final return-value construction.

## Dependencies
- Header dependencies: `asm/regdef.h`.

## Integration Points
The file integrates as an internal Alpha helper: higher-level string, memory, or arithmetic routines branch or call into `__stxcpy` rather than reimplementing the low-level logic.

## Risks
- Hand-written assembly is tightly coupled to Alpha/ARC calling conventions, alignment behavior, and instruction scheduling; small edits can introduce subtle ABI or correctness regressions.
- The fast paths rely on local-label control flow and word-at-a-time tricks, which are efficient but difficult to reason about during review or porting.

## Test/Build Signals
- Export visibility: `__stxcpy`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
