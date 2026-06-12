# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/operations/current_path.cc

## Purpose
This file exercises `std::filesystem::current_path` and related overloads to confirm current working directory queries and updates. The test is written as a runtime conformance check for libstdc++'s filesystem implementation.

## Important APIs/Data Structures
Key surfaced names in this file include `fs`, `current_path`, `temp_directory_path`.
The include set shows the test boundary: `<filesystem>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>`.

## Control Flow
`main()` drives the test by calling test01, test02. Those helpers build representative inputs, evaluate 4 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. `testsuite_fs.h` provides filesystem-specific helpers such as temporary or nonexistent paths and cleanup wrappers.

## Integration Points
DejaGNU directives set the execution mode: `dg-do run { target c++17 `, `dg-require-filesystem-ts "" `. The test is integrated into the filesystem TS gating used by libstdc++ to skip unsupported targets.

## Risks
Filesystem behavior can vary across kernels and filesystems, especially around permissions, symlink support, special files, timestamps, and current-directory handling.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 4 `VERIFY` checks. Notable anchors: 15.11 Current path [fs.op.current_path].
