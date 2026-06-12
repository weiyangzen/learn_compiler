# Research: sources/linux/tools/tracing/rtla/tests/unit/Makefile.unit

## Purpose
`Makefile.unit` adds RTLA unit-test build and run targets for the Check-based `unit_tests` executable.

## Important APIs/Data Structures
It defines `UNIT_TESTS` as `$(OUTPUT)unit_tests` and `UNIT_TESTS_IN` as `$(UNIT_TESTS)-in.o`. The `unit-tests` target is the public entry point.

## Control Flow
The object target invokes the kernel tools build helper with `$(build)=unit_tests`. The executable links `$(UNIT_TESTS_IN)` with `-lcheck`. The `unit-tests` target runs the executable only when `feature-libcheck` is `1`; otherwise it prints a skip message.

## Dependencies
It depends on the surrounding Linux tools build system, `$(OUTPUT)`, `$(CC)`, `$(LDFLAGS)`, `$(QUIET_LINK)`, `$(Q)`, `FORCE`, and libcheck discovery.

## Integration Points
The RTLA build includes this fragment to make local unit tests available without requiring libcheck for normal builds.

## Risks
If `feature-libcheck` detection is wrong, tests may silently skip or fail link. The target assumes the `unit_tests` build description exists in the same test directory.

## Test/Build Signals
`make unit-tests` is the signal. Passing output comes from the Check runner in `unit_tests`; missing dependency prints an explicit skip line.
