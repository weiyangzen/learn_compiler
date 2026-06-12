# Research: sources/llvm-project/libc/test/src/unistd/CMakeLists.txt

## Purpose
registers the unistd unit-test suite and the broad set of file, process, descriptor, pipe, and option-parsing entrypoints it covers.

## Important APIs/Data Structures
- CMake APIs used here include `add_custom_target`, `add_libc_unittest`, `add_libc_test`, `add_header_library`, and target fields such as `SRCS`, `HDRS`, `DEPENDS`, and conditional guards.
- `libc_unistd_unittests`
- `alarm_test`
- `access_test`
- `chdir_test`
- `chown_test`
- `dup_test`
- `dup2_test`
- `dup3_test`
- `faccessat_test`
- `fchdir_test`
- `fchown_test`
- `ftruncate_test`
- Source references in this file: `alarm_test.cpp`, `access_test.cpp`, `chdir_test.cpp`, `chown_test.cpp`, `dup_test.cpp`, `dup2_test.cpp`, `dup3_test.cpp`, `faccessat_test.cpp`, `fchdir_test.cpp`, `fchown_test.cpp`, `ftruncate_test.cpp`, `pread_pwrite_test.cpp`, `read_write_test.cpp`, `link_test.cpp`, `linkat_test.cpp`, `lseek_test.cpp`, `pipe_test.cpp`, `pipe2_test.cpp`, `rmdir_test.cpp`, `swab_test.cpp`, `readlink_test.cpp`, `readlinkat_test.cpp`, `setsid_test.cpp`, `symlink_test.cpp`, `symlinkat_test.cpp`, `truncate_test.cpp`, `unlink_test.cpp`, `unlinkat_test.cpp`, `gethostname_test.cpp`, `getpagesize_test.cpp`, `getgid_test.cpp`, `getpid_test.cpp`, `getppid_test.cpp`, `getsid_test.cpp`, `getuid_test.cpp`, `isatty_test.cpp`, `geteuid_test.cpp`, `syscall_test.cpp`, `sysconf_test.cpp`, `fpathconf_test.cpp`, `pathconf_test.cpp`, `getopt_test.cpp`, `getentropy_test.cpp`, `_exit_test.cpp`.

## Control Flow
- CMake evaluates this file declaratively: each target block names sources, then attaches dependency labels needed by the LLVM libc test builder.
- Conditional logic, when present, gates tests on platform/compiler support before the targets are registered.
- The generated test binaries run independently; this file only defines their build graph and does not implement runtime assertions.

## Dependencies
- `libc.hdr.signal_macros`
- `libc.hdr.types.struct_timespec`
- `libc.include.unistd`
- `libc.src.signal.signal`
- `libc.src.time.nanosleep`
- `libc.src.unistd.alarm`
- `libc.src.errno.errno`
- `libc.src.fcntl.open`
- `libc.src.unistd.access`
- `libc.src.unistd.close`
- `libc.src.unistd.unlink`
- `libc.test.UnitTest.ErrnoCheckingTest`
- `libc.test.UnitTest.ErrnoSetterMatcher`
- `libc.hdr.fcntl_macros`
- `libc.src.unistd.chdir`
- `libc.src.unistd.chown`
- `libc.src.unistd.getuid`
- `libc.src.unistd.getgid`
- `libc.src.unistd.dup`
- `libc.src.unistd.read`
- `libc.src.unistd.write`
- `libc.src.unistd.dup2`
- `libc.src.unistd.dup3`
- `libc.src.unistd.faccessat`
- `libc.src.unistd.fchdir`
- `libc.src.unistd.fchown`
- `libc.src.unistd.ftruncate`
- `libc.src.__support.CPP.string_view`
- `libc.src.unistd.fsync`
- `libc.src.unistd.pread`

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
- File size signal: 685 lines, 45 declared target(s), 70 dependency label(s).
