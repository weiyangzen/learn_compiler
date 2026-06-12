# Research: sources/llvm-project/libc/test/src/sched/affinity_test.cpp

## Purpose
This unit test validates LLVM libc `sched` behavior exposed by the source file name `affinity_test.cpp`. It exercises the namespaced libc wrappers and checks return codes, state changes, and standards-visible edge cases.

## Important APIs/Data Structures
- Includes visible from the file: `src/__support/OSUtil/syscall.h`, `src/sched/sched_getaffinity.h`, `src/sched/sched_setaffinity.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `hdr/types/cpu_set_t.h`, `hdr/types/pid_t.h`, `sys/syscall.h`.
- Direct `LIBC_NAMESPACE` symbols referenced: `syscall_impl`, `sched_getaffinity`, `sched_setaffinity`.
- Generated-test or build-style macros/calls visible in source: `ASSERT_GT`, `ASSERT_THAT`.
- Unit-test cases declared: `LlvmLibcSchedAffinityTest.SmokeTest`, `LlvmLibcSchedAffinityTest.BadMask`.
- Uses `cpu_set_t` and CPU affinity helper macros to validate scheduler affinity behavior.

## Control Flow
- Each `TEST` or `TEST_F` body is registered independently with the LLVM libc unit-test framework.
- Assertions call the namespaced libc implementation and compare return values, output parameters, exception flags, or mutated state.

## Dependencies
- Direct dependencies are the listed includes: `src/__support/OSUtil/syscall.h`, `src/sched/sched_getaffinity.h`, `src/sched/sched_setaffinity.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `hdr/types/cpu_set_t.h`, `hdr/types/pid_t.h`, `sys/syscall.h`.
- The LLVM libc unit-test framework supplies `TEST`, `TEST_F`, and assertion macros.
- LLVM libc `hdr/` proxy headers provide platform-neutral macro or type definitions used by the test.

## Integration Points
- Path placement under `sources/llvm-project/libc/test/src/sched` ties the file to that LLVM libc test subtree.
- Implementation integration is through `LIBC_NAMESPACE::` references, avoiding accidental calls to the host libc symbols.
- Implementation or support headers integrated here include `src/__support/OSUtil/syscall.h`, `src/sched/sched_getaffinity.h`, `src/sched/sched_setaffinity.h`.
- Build-system integration is expected through the adjacent `CMakeLists.txt` in the same subtree or parent test directory.

## Risks
- Scheduler tests may depend on kernel support, CPU affinity availability, permissions, or host CPU topology.

## Test/Build Signals
- Visible unit-test registration count: 2 `TEST`/`TEST_F` case(s).
- Visible generated-test registration comes from `ASSERT_GT`, `ASSERT_THAT`.
- Assertions in the source provide pass/fail signals through `ASSERT_*` or `EXPECT_*` macros.
- A compile failure would most likely come from missing included headers, unavailable platform types/constants, or an unregistered libc target dependency.
- No build or test command was run for this report; signals are derived from the assigned source file only.
