# Research: sources/linux/arch/alpha/lib/udiv-qrnnd.S

## Purpose
Implements `__udiv_qrnnd`, a low-level unsigned divide helper used by multiprecision arithmetic and Alpha soft-fp support.

## Important APIs/Data Structures
- `__udiv_qrnnd`: primary assembly symbol provided or referenced by this file.
- Local labels such as `$loop1`, `$largedivisor`, and `$loop2`: structure the alignment, loop, and exit subpaths inside the hand-written assembly.
- Header dependencies `linux/export.h`: provide register aliases, export macros, or ABI definitions used by the assembly.

## Control Flow
The routine performs a restoring-division style loop over a 128-bit numerator split across `n1:n0`, with a special path for large divisors that normalizes the operand layout differently. It stores the remainder through the pointer argument and returns the quotient in the standard Alpha return register.

## Dependencies
- Header dependencies: `linux/export.h`.

## Integration Points
This symbol is exported because higher-level arithmetic helpers, notably the Alpha soft-fp glue, call it as a building block for division without depending on compiler runtime internals.

## Risks
- Hand-written assembly is tightly coupled to Alpha/ARC calling conventions, alignment behavior, and instruction scheduling; small edits can introduce subtle ABI or correctness regressions.
- The fast paths rely on local-label control flow and word-at-a-time tricks, which are efficient but difficult to reason about during review or porting.

## Test/Build Signals
- Export visibility: `__udiv_qrnnd`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
