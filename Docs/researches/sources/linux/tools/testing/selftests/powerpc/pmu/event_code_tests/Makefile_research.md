# Research: sources/linux/tools/testing/selftests/powerpc/pmu/event_code_tests/Makefile

## Purpose
Defines the event_code_tests build targets and links each generated test with shared PMU event and sampling helper objects.

## Important APIs/Data Structures
- Make variables define generated tests, local headers, flags, or libraries: `TEST_GEN_PROGS` -> `group_constraint_pmc56_test group_pmc56_exclude_constraints_test group_constraint_pmc_count_test \`; `CFLAGS` -> `-m64`.

## Control Flow
Build control flows through variable assignment, inclusion of shared selftest make fragments, object prerequisites, and per-target flag/library rules rather than runtime execution.

## Dependencies
- Depends on the surrounding kselftest make infrastructure referenced by included make fragments and target prerequisites.

## Integration Points
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- The file belongs to `pmu/event_code_tests`; those tests share event wrappers and sampling/platform helpers through the local Makefile.
- Integration is expressed through included make fragments, object prerequisites, and per-target CFLAGS/LDLIBS.

## Risks
- Build-list drift is the main risk: missing object prerequisites or flags can make tests compile differently from their runtime assumptions.

## Test/Build Signals
- Build signal comes from Makefile variables such as `TEST_GEN_PROGS`, per-target prerequisites, and included selftest make fragments.
