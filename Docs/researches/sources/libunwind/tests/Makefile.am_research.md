# Research: sources/libunwind/tests/Makefile.am

## Purpose
Defines the libunwind test matrix, source-to-target wiring, architecture conditionals, and linker settings for the test programs in this subset.

## Important APIs/Data Structures
Automake variables such as `check_PROGRAMS_*`, `noinst_PROGRAMS_*`, per-target `_SOURCES`/`_LDADD`, `TESTS`, `XFAIL_TESTS`, and the custom `perf` target.

## Control Flow
Build logic first partitions tests by common, platform-dependent, and architecture-specific groups. It then adds optional ptrace, setjmp, coredump, and C++ exception targets, and finally assigns link libraries so each generic (`G*`) or local-only (`L*`) executable binds to the intended libunwind variant.

## Dependencies
References `$(LIBUNWIND)`, `$(LIBUNWIND_local)`, ptrace/coredump libraries, `flush-cache.S`, IA64 assembly helpers, and many non-listed test sources.

## Integration Points
This file is the integration hub for all listed tests. It also explains wrapper relationships such as `Ltest-bt.c` reusing `Gtest-bt.c`, and arch-only composites such as `ia64_test_dyn1_SOURCES`.

## Risks
Conditional logic is extensive. A small link-flag or source-list mistake can silently test the wrong library variant or skip a scenario on one architecture.

## Test/Build Signals
By definition this file is the build signal source: every listed test target or benchmark in this subset is declared or linked here.
