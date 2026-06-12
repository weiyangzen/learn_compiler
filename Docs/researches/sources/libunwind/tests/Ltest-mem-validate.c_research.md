# Research: sources/libunwind/tests/Ltest-mem-validate.c

## Purpose
Ensures local unwinding stops cleanly when it reaches an unreadable stack page and after file descriptors have been closed in a forked child.

## Important APIs/Data Structures
`mprotect()`, `fork()`, `wait()`, `unw_getcontext()`, `unw_init_local()`, `unw_get_reg()`, `unw_step()`.

## Control Flow
Protects the page containing the original stack-start marker with `PROT_NONE`, then recursively consumes stack and performs a backtrace that should take several safe steps before unwinding stops. The test forks repeatedly, closes candidate file descriptors in the child, and reruns the walk to confirm validation does not rely on inherited descriptors.

## Dependencies
Uses local-only libunwind plus `mmap`/process-control interfaces.

## Integration Points
Built as `Ltest-mem-validate` and linked against both generic and local libunwind in `tests/Makefile.am`.

## Risks
The test assumes a minimum safe unwind depth before the protected page is touched; stack-layout changes can make the threshold brittle.

## Test/Build Signals
Direct check target in `Makefile.am`.
