# Research: sources/linux/tools/testing/selftests/powerpc/pmu/sampling_tests/Makefile

## Purpose
Defines the sampling_tests build targets and links sampling executables with the shared PMU event and sampling helper sources.

## Important APIs/Data Structures
- Make variables define generated tests, local headers, flags, or libraries: `TEST_GEN_PROGS` -> `mmcr0_exceptionbits_test mmcr0_cc56run_test mmcr0_pmccext_test \`; `CFLAGS` -> `-m64`.

## Control Flow
Build control flows through variable assignment, inclusion of shared selftest make fragments, object prerequisites, and per-target flag/library rules rather than runtime execution.

## Dependencies
- Depends on the surrounding kselftest make infrastructure referenced by included make fragments and target prerequisites.

## Integration Points
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- The file belongs to `pmu/sampling_tests`; those tests share `event.c` and `misc.c` for PMU sampling functionality.
- Integration is expressed through included make fragments, object prerequisites, and per-target CFLAGS/LDLIBS.

## Risks
- Build-list drift is the main risk: missing object prerequisites or flags can make tests compile differently from their runtime assumptions.

## Test/Build Signals
- Build signal comes from Makefile variables such as `TEST_GEN_PROGS`, per-target prerequisites, and included selftest make fragments.
