# Research: sources/linux/arch/sparc/kernel/sun4v_mcd.S

## Purpose
This file provides a minimal Sun4v precise exception entry point for memory corruption detected (MCD) events. It is a thin assembly bridge that hands trap context to a C helper and then returns through the normal trap path.

## Important APIs/data structures
- Entry point: `sun4v_mcd_detect_precise`.
- Called C helper: `sun4v_mem_corrupt_detect_precise`.
- Trap-frame handoff convention: `%o0` receives `PTREGS_OFF` frame address, `%o1/%o2` carry `%l4/%l5`.

## Control flow
- The handler copies saved trap-local registers into output arguments, calls `sun4v_mem_corrupt_detect_precise`, and then branches to `rtrap` for trap return.

## Dependencies
- The surrounding SPARC trap-save convention that places relevant state in `%l4/%l5` and on the `PTREGS_OFF` stack frame.
- C-side memory-corruption detection/reporting logic.

## Integration points
- Intended to be installed into the Sun4v trap table for precise MCD exceptions.
- Acts only as a handoff layer; all policy and logging reside in the C helper.

## Risks
- Very little local logic, but correctness depends entirely on trap-frame conventions and the C helper honoring the exception context.
- Any mismatch in expected saved-register semantics would misreport corruption state.

## Test/build signals
- Build signal is straightforward assembly linkage.
- Runtime signal is successful invocation of the memory-corruption reporting path without trapping recursively.
