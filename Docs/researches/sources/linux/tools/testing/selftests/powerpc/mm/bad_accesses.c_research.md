# Research: sources/linux/tools/testing/selftests/powerpc/mm/bad_accesses.c

## Purpose
Exercises bad memory accesses to verify PowerPC reports expected segmentation errors and preserves process behavior around invalid addresses.

## Important APIs/Data Structures
Defines `segv_handler()`, `bad_access()`, `test()`, and `main()`. Uses constants like `SEGV_BNDERR` and a high `PAGE_OFFSET` boundary.

## Control Flow
The test installs a SIGSEGV handler with `setjmp` recovery, forks or isolates dangerous accesses, performs reads/writes/branches against invalid addresses, and checks the signal code/result for each case.

## Dependencies
Uses signal recovery, process wait APIs, stdio/stdlib/string, and `utils.h`.

## Integration Points
Built as an mm generated program and validates user/kernel fault classification for bad access paths.

## Risks
Invalid access tests are sensitive to address-space layout and kernel fault-code semantics. A wrong expected address range can turn a diagnostic test into a crash or false failure.

## Test/Build Signals
Build signal is `bad_accesses`; runtime pass means all bad access cases generated expected signals and the parent observed expected child status.
