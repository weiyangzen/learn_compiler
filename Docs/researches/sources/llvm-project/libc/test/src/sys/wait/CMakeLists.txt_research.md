# Research: sources/llvm-project/libc/test/src/sys/wait/CMakeLists.txt

## Purpose
documents the local LLVM libc test or build file `sources/llvm-project/libc/test/src/sys/wait/CMakeLists.txt`.

## Important APIs/Data Structures
- CMake APIs used here include `add_custom_target`, `add_libc_unittest`, `add_libc_test`, `add_header_library`, and target fields such as `SRCS`, `HDRS`, `DEPENDS`, and conditional guards.
- `libc_sys_wait_unittests`
- `waitpid_test`
- `wait4_test`
- Source references in this file: `waitpid_test.cpp`, `wait4_test.cpp`.

## Control Flow
- CMake evaluates this file declaratively: each target block names sources, then attaches dependency labels needed by the LLVM libc test builder.
- Conditional logic, when present, gates tests on platform/compiler support before the targets are registered.
- The generated test binaries run independently; this file only defines their build graph and does not implement runtime assertions.

## Dependencies
- `libc.include.sys_wait`
- `libc.src.errno.errno`
- `libc.src.sys.wait.waitpid`
- `libc.test.UnitTest.ErrnoCheckingTest`
- `libc.test.UnitTest.ErrnoSetterMatcher`
- `libc.src.sys.wait.wait4`

## Integration Points
- Integrates with the surrounding LLVM libc CMake test harness through named unittest, test, custom, or header-library targets.
- The target names correspond to sibling test sources from this work item, so changes here affect whether those tests build and what libc entrypoints they link.
- Dependency labels bind the tests to implementation objects under `src/...` and to shared unit-test support targets.

## Risks
- Missing or stale dependency labels can make tests fail to link even if the source compiles by itself.
- Conditional guards may accidentally skip coverage on a supported platform or enable a test where the underlying syscall/API is unavailable.
- Because this is a build map, target renames must stay synchronized with source filenames and any external test invocations.

## Test/Build Signals
- Primary signal is successful CMake generation and build of the targets listed above.
- Runtime signal comes from the sibling unit tests this file registers.
- File size signal: 29 lines, 3 declared target(s), 6 dependency label(s).
