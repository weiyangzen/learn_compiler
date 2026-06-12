# Research: sources/linux/tools/testing/selftests/timens/timens.c

## Purpose
Core time namespace test that verifies clock offsets through normal libc/vDSO and raw syscall paths.

## Important APIs/Data Structures
Defines `struct test_clock`, a `clocks` table mapping clock ids to offset ids, namespace fd state, `switch_ns`, `init_namespaces`, and `test_gettime`.

## Control Flow
Main initializes parent/child time namespaces, applies offsets for monotonic and boottime, then for each clock verifies parent namespace time, child namespace time, and raw syscall behavior match expected offsets.

## Dependencies
Depends on `timens.h`, `log.h`, `/proc/self/ns/time`, `/proc/self/ns/time_for_children`, `setns`, clock APIs, and namespace support.

## Integration Points
This is the primary timens executable in `TEST_GEN_PROGS`, providing baseline coverage used conceptually by the more focused tests.

## Risks
Clock support varies by kernel config; unsupported alarm/POSIX timers are skipped through helpers. Namespace fd management is central and failures abort the run.

## Test/Build Signals
Build through timens Makefile. Runtime pass/fail comes from kselftest assertions over clock offset comparisons.
