# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/exc_validate.c

## Purpose
Validates copy-user exception behavior by deliberately copying across protected pages and comparing optimized loops with a reference implementation.

## Important APIs/Data Structures
Defines a SIGSEGV handler that adjusts NIA from exception tables, counters for passed/failed tests, `do_one_test`, `test_copy_exception`, and `main`; calls `COPY_LOOP` and `test_copy_tofrom_user_reference`.

## Control Flow
The test installs the handler, creates mapped/protected buffers, runs a matrix of destination/source/length cases, and checks remaining-byte counts against the reference.

## Dependencies
Depends on signal/ucontext details, `mmap`/`mprotect`, `utils.h`, exception-table symbols emitted by assembly, and the harness.

## Integration Points
Linked by `copyuser_64_exc_t*` targets to verify fault fixups for imported copy loops.

## Risks
Signal context layout differs by libc/ABI, handled with conditional macros. Fault address and instruction pointer recovery must match generated assembly exactly.

## Test/Build Signals
Pass is harness success after all exception cases. Failures indicate mismatched return counts, bad signal recovery, or unexpected memory faults.
