# Research: sources/linux/tools/testing/selftests/powerpc/signal/signal.S

## Purpose
Assembly helpers that send signals from normal and transactional contexts for signal delivery tests. This file has 46 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `signal_self`, `tm_signal_self`.

## Control Flow
Assembly entry points are reached from C harnesses or process startup. The code uses PowerPC instructions directly, branches through labeled blocks, and returns or exits through the ABI expected by the caller.

## Dependencies
Explicit includes/imports: `basic_asm.h`. Additional dependencies: POSIX signal/ucontext interfaces and PowerPC ABI-specific context layout.

## Integration Points
Integrates with the signal selftest Makefile and assembly helpers, validating kernel signal frame construction, restart handling, and sigreturn validation.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; assembly depends on exact PowerPC instruction encoding, register conventions, and build flags.

## Test/Build Signals
Assembler and linker success confirm symbol compatibility; runtime signal comes from the C harness or startup wrapper that calls these labels. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
