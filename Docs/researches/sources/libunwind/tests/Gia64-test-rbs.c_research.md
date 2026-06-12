# Research: sources/libunwind/tests/Gia64-test-rbs.c

## Purpose
Checks difficult IA64 unwinding and resumption cases across multiple backing stores and very large stacked-register frames.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`, `unw_set_reg()`, `unw_resume()`, plus helpers from `ia64-test-rbs.h` and assembly files outside this subset.

## Control Flow
Randomly composes a chain of spill functions so enough stacked registers are dirtied to consume the physical register stack. `unwind_and_resume()` then walks up a chosen number of frames, rewrites the saved IP to a resumption label, plants return values in EH registers, and resumes execution; the caller checks that control landed at the expected frame depth.

## Dependencies
Depends on [ia64-test-rbs.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/ia64-test-rbs.h) and external assembly helpers named there.

## Integration Points
Built as `Gia64-test-rbs` and linked with both generic and local libunwind according to `tests/Makefile.am`. `Lia64-test-rbs.c` is the local-only companion.

## Risks
The test leans on randomized frame composition and IA64 register-stack limits, so failures may depend on architecture-specific corner cases rather than straightforward functional bugs.

## Test/Build Signals
Direct IA64 check target in `Makefile.am`.
