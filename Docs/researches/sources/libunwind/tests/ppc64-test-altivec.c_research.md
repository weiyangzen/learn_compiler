# Research: sources/libunwind/tests/ppc64-test-altivec.c

## Purpose
Checks that local unwinding on PPC64 can recover non-volatile AltiVec register state and symbol information from recursive vector-heavy frames.

## Important APIs/Data Structures
- libunwind APIs: unw_fpreg_t, unw_cursor_t, unw_word_t, unw_context_t, unw_getcontext, unw_init_local, unw_get_reg, unw_get_fpreg, unw_get_vreg, unw_regname, unw_get_proc_name, unw_step
- local entry points: main, vec_stack
- macros/constants: panic

## Control Flow
The recursion descends through `vec_stack`, keeping multiple vector values live across the recursive call. At the base case it unwinds locally, reads `UNW_PPC64_V30` with `unw_get_fpreg`, prints the recovered vector lanes, and steps frame by frame until completion.

## Dependencies
- headers: <libunwind.h>, <stdio.h>, <stdlib.h>, <string.h>, <unistd.h>, <altivec.h>, <sys/resource.h>

## Integration Points
- Depends on sibling helpers `vec_init` and `vec_print` from `ppc64-test-altivec-utils.c` and on libunwind register naming for `UNW_PPC64_V30`.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
