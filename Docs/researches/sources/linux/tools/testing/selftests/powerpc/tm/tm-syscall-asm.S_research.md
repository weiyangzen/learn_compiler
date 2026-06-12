# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm-syscall-asm.S

## Purpose
Assembly helpers that issue getppid through sc/scv from active and suspended transactions. This file has 63 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `getppid_tm_active`, `getppid_tm_suspended`, `getppid_scv_tm_active`, `getppid_scv_tm_suspended`.

## Control Flow
Assembly entry points are reached from C harnesses or process startup. The code uses PowerPC instructions directly, branches through labeled blocks, and returns or exits through the ABI expected by the caller.

## Dependencies
Explicit includes/imports: `basic_asm.h`, `asm/unistd.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; assembly depends on exact PowerPC instruction encoding, register conventions, and build flags.

## Test/Build Signals
Assembler and linker success confirm symbol compatibility; runtime signal comes from the C harness or startup wrapper that calls these labels. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
