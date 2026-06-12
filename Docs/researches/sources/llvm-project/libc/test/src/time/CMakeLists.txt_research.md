# Research: sources/llvm-project/libc/test/src/time/CMakeLists.txt

## Purpose
registers the time library tests, including clock, conversion, formatting, sleeping, and civil-time helpers.

## Important APIs/Data Structures
- CMake APIs used here include `add_custom_target`, `add_libc_unittest`, `add_libc_test`, `add_header_library`, and target fields such as `SRCS`, `HDRS`, `DEPENDS`, and conditional guards.
- `libc_time_unittests`
- `asctime_test`
- `asctime_r_test`
- `ctime_test`
- `ctime_r_test`
- `localtime_test`
- `localtime_r_test`
- `clock_gettime_test`
- `clock_getres_test`
- `clock_settime_test`
- `difftime_test`
- `gettimeofday_test`
- Source references in this file: `asctime_test.cpp`, `TmHelper.h`, `TmMatcher.h`, `asctime_r_test.cpp`, `ctime_test.cpp`, `ctime_r_test.cpp`, `localtime_test.cpp`, `localtime_r_test.cpp`, `clock_gettime_test.cpp`, `clock_getres_test.cpp`, `clock_settime_test.cpp`, `difftime_test.cpp`, `gettimeofday_test.cpp`, `gmtime_test.cpp`, `gmtime_r_test.cpp`, `mktime_test.cpp`, `nanosleep_test.cpp`, `strftime_test.cpp`, `time_test.cpp`, `timespec_get_test.cpp`, `clock_test.cpp`.

## Control Flow
- CMake evaluates this file declaratively: each target block names sources, then attaches dependency labels needed by the LLVM libc test builder.
- Conditional logic, when present, gates tests on platform/compiler support before the targets are registered.
- The generated test binaries run independently; this file only defines their build graph and does not implement runtime assertions.

## Dependencies
- `libc.hdr.errno_macros`
- `libc.src.time.asctime`
- `libc.hdr.types.struct_tm`
- `libc.src.time.time_constants`
- `libc.test.UnitTest.ErrnoCheckingTest`
- `libc.src.time.asctime_r`
- `libc.include.time`
- `libc.hdr.types.time_t`
- `libc.src.time.ctime`
- `libc.src.time.ctime_r`
- `libc.src.time.localtime`
- `libc.src.time.localtime_r`
- `libc.src.time.clock_gettime`
- `libc.hdr.types.struct_timespec`
- `libc.hdr.time_macros`
- `libc.src.time.clock_getres`
- `libc.src.time.clock_settime`
- `libc.src.time.difftime`
- `libc.src.__support.FPUtil.fp_bits`
- `libc.src.time.gettimeofday`
- `libc.hdr.types.struct_timeval`
- `libc.src.time.gmtime`
- `libc.src.__support.CPP.limits`
- `libc.src.time.gmtime_r`
- `libc.src.time.mktime`
- `libc.src.time.nanosleep`
- `libc.src.time.strftime`
- `libc.src.time.time`
- `libc.src.__support.time.clock_gettime`
- `libc.src.errno.errno`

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
- File size signal: 274 lines, 20 declared target(s), 33 dependency label(s).
