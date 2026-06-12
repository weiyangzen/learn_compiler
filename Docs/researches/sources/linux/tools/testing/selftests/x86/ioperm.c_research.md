# Research: sources/linux/tools/testing/selftests/x86/ioperm.c

## Purpose
This selftest validates x86 `ioperm()` I/O bitmap behavior, including permission enabling/disabling, fork inheritance, bitmap unsharing, and privilege checks.

## Important APIs/Data Structures
It uses `ioperm()`, `outb`, `setjmp`/`longjmp` from a `SIGSEGV` handler, CPU affinity, fork/wait, and `setresuid()`. Helpers `expect_ok()` and `expect_gp()` classify whether port I/O succeeds or faults.

## Control Flow
The test pins to CPU 0, verifies selected ports initially fault, enables port `0x80`, checks access, disables it, checks again, forks to verify child inheritance and child-local bitmap changes, confirms the parent remains unaffected, then drops privileges and verifies disabling remains allowed while re-enabling fails.

## Dependencies
It depends on x86 port I/O instructions, kernel `ioperm()` support, root privileges for enabling I/O permissions, signal handling, and scheduler affinity.

## Integration Points
The x86 Makefile builds this for both 32-bit and 64-bit when available.

## Risks
Port I/O access may require privileges and can be affected by virtualization. The test uses real port numbers `0x80` and `0xed`.

## Test/Build Signals
If enabling permissions fails, it reports an `[OK]` message suggesting root and exits successfully. Unexpected access/fault behavior increments `nerrs` or exits with failure.
