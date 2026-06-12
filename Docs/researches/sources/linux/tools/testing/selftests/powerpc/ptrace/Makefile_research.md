# Research: sources/linux/tools/testing/selftests/powerpc/ptrace/Makefile

## Purpose
Defines ptrace selftest build targets, 64-bit-only programs, transactional-memory variants, assembly prerequisites, and target-specific flags.

## Important APIs/Data Structures
- Uses ptrace request paths and PowerPC debug/register structures to inspect or modify tracee state.
- Make variables define generated tests, local headers, flags, or libraries: `TM_TESTS` -> `ptrace-tm-gpr`; `TM_TESTS` -> `ptrace-tm-spd-gpr`; `TM_TESTS` -> `ptrace-tm-spd-tar`; `TM_TESTS` -> `ptrace-tm-spd-vsx`; `TM_TESTS` -> `ptrace-tm-spr`; `TM_TESTS` -> `ptrace-tm-tar`; `TM_TESTS` -> `ptrace-tm-vsx`; `TESTS_64` -> `$(TM_TESTS)`.

## Control Flow
Build control flows through variable assignment, inclusion of shared selftest make fragments, object prerequisites, and per-target flag/library rules rather than runtime execution.

## Dependencies
- Depends on pthreads for multi-threaded breakpoint workload coverage.
- Depends on the surrounding kselftest make infrastructure referenced by included make fragments and target prerequisites.

## Integration Points
- The file participates in the ptrace selftest directory build and may link with shared harness, utils, reg helpers, pkey helpers, or assembly tracee code.
- Integration is expressed through included make fragments, object prerequisites, and per-target CFLAGS/LDLIBS.

## Risks
- ptrace and hardware-breakpoint behavior varies by CPU debug feature availability, kernel permissions, and 32/64-bit ABI details.
- Build-list drift is the main risk: missing object prerequisites or flags can make tests compile differently from their runtime assumptions.

## Test/Build Signals
- Build signal comes from Makefile variables such as `TEST_GEN_PROGS`, per-target prerequisites, and included selftest make fragments.
