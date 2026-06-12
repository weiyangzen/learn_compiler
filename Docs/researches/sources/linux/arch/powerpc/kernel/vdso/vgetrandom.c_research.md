# Research: sources/linux/arch/powerpc/kernel/vdso/vgetrandom.c

## Purpose
This file is the PowerPC C wrapper for the vDSO `getrandom()` implementation, delegating to the common `__cvdso_getrandom` helper.

## Important APIs/Data Structures
- `ssize_t __c_kernel_getrandom(void *buffer, size_t len, unsigned int flags, void *opaque_state, size_t opaque_len)`
- Calls `__cvdso_getrandom(...)` directly.

## Control Flow
There is no local branching beyond the call/return path: the wrapper forwards all arguments to the common helper and returns its result.

## Dependencies
- Common vDSO getrandom implementation exposed through `__cvdso_getrandom`.
- Time/types headers for user-visible ABI types.

## Integration Points
- Called by the assembly entry point in `getrandom.S`.
- Linked into the vDSO images when the Makefile enables getrandom support.

## Risks
- Minimal logic locally; primary risk is ABI drift between the assembly wrapper, this helper signature, and the common implementation.

## Test/Build Signals
- Build-time integration comes from the vDSO Makefile rules for `vgetrandom-32.o` and `vgetrandom-64.o`.
- Runtime correctness is reflected in working vDSO-backed `getrandom()` calls.
