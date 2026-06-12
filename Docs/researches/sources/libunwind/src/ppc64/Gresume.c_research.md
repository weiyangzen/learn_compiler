# Research: sources/libunwind/src/ppc64/Gresume.c

## Purpose
Restores execution from a PPC64 cursor. It contains the local `setcontext()` resume path and the generic machine-state copy loop used before calling the address-space resume callback.

## Important APIs/Data Structures
Important APIs are `ppc64_local_resume()`, `unw_resume()`, and `establish_machine_state()`. Key structures are `struct cursor`, its embedded DWARF state, and the active accessor table in `c->dwarf.as->acc`.

## Control Flow
`establish_machine_state()` iterates registers up to `UNW_REG_LAST`, reads them from the cursor through scalar or FP accessors, and writes them back through the address-space callbacks. `unw_resume()` calls that helper and then invokes `as->acc.resume`. For local resumes, `ppc64_local_resume()` calls `setcontext()` on the saved `ucontext_t` unless a signal frame is detected, in which case the current stub aborts.

## Dependencies
Depends on `<stdlib.h>`, `unwind_i.h`, `unw_is_fpreg()`, and a valid local `ucontext_t` for the local path.

## Integration Points
Integrates cursor mutation with actual control transfer for both local and accessor-driven address spaces.

## Risks
Largest risk is incomplete signal-frame resume: the local signal path is an aborting stub. Exhaustive register-copy loops also depend on correct register classification and range definitions.

## Test/Build Signals
Build signal is successful linkage to `setcontext()` and resume hooks. Runtime signal requires explicit resume testing, especially for signal frames.
