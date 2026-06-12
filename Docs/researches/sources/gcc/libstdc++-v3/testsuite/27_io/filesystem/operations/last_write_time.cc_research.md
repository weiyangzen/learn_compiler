# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/operations/last_write_time.cc

## Purpose
This file exercises `std::filesystem::last_write_time` and related overloads to confirm timestamp reads and writes. The test is written as a runtime conformance check for libstdc++'s filesystem implementation.

## Important APIs/Data Structures
Key surfaced names in this file include `time_type`, `sys_time_32b`, `chrono`, `nonexistent_path`, `make_error_code`, `code`, `count`, `c_str`, `string`, `path1`, `zero`.
The include set shows the test boundary: `<filesystem>`, `<limits>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>`, `<stdio.h>`.

## Control Flow
`main()` drives the test by calling test01, test02. Those helpers build representative inputs, evaluate 30 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<limits>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>`, `<stdio.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. `testsuite_fs.h` provides filesystem-specific helpers such as temporary or nonexistent paths and cleanup wrappers.

## Integration Points
DejaGNU directives set the execution mode: `dg-do run { target c++17 `, `dg-require-filesystem-ts "" `, `dg-require-target-fs-lwt "" `. The test is integrated into the filesystem TS gating used by libstdc++ to skip unsupported targets. Implementation feature macros influence the active branches: `_GLIBCXX_HAVE_FCNTL_H`, `_GLIBCXX_HAVE_UTIME_H`, `_GLIBCXX_USE_UTIMENSAT`.

## Risks
Filesystem behavior can vary across kernels and filesystems, especially around permissions, symlink support, special files, timestamps, and current-directory handling. Cleanup failures can leave behind state that perturbs later tests if the harness aborts early.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 30 `VERIFY` checks. Notable anchors: 15.25 Permissions [fs.op.last_write_time].
