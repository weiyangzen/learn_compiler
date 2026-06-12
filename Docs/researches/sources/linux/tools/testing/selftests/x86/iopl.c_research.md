# Research: sources/linux/tools/testing/selftests/x86/iopl.c

## Purpose
This selftest validates x86 `iopl()` behavior, especially that port I/O permissions work while privileged interrupt instructions such as CLI/STI remain blocked or safely emulated.

## Important APIs/Data Structures
It uses `iopl()`, `ioperm()`, `outb`, inline `cli/sti`, signal recovery with `setjmp`, fork/wait, CPU affinity, and privilege dropping through `setresuid()`.

## Control Flow
The test probes `iopl(3)`, verifies CLI/STI behavior and port output at IOPL 3, establishes an I/O bitmap and restores IOPL 0, verifies bitmap behavior, forks a child that uses IOPL 3, confirms parent isolation, then checks unprivileged transitions from IOPL 3 to 0 and denial from 0 back to 3.

## Dependencies
It depends on x86 IOPL support, kernel emulation/permission policy, root privileges for raising IOPL, and signal handling.

## Integration Points
The x86 Makefile builds this for both supported bitnesses. It shares signal helper patterns with `ioperm.c`.

## Risks
Behavior varies across kernels and virtualized environments; unsupported or unprivileged `iopl(3)` paths are treated as acceptable exits with explanatory output.

## Test/Build Signals
`[OK]`, `[FAIL]`, and `[WARN]` messages indicate each permission and instruction behavior. Nonzero exit means accumulated errors.
