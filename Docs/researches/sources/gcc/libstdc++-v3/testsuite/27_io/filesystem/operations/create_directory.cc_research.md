# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/operations/create_directory.cc

## Purpose
This file exercises `std::filesystem::create_directory` and related overloads to confirm directory creation semantics. The test is written as a runtime conformance check for libstdc++'s filesystem implementation.

## Important APIs/Data Structures
Key surfaced names in this file include `fs`, `nonexistent_path`, `create_directory`, `create_directory_symlink`, `code`, `path1`.
The include set shows the test boundary: `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`.

## Control Flow
`main()` drives the test by calling test01. Those helpers build representative inputs, evaluate 17 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. `testsuite_fs.h` provides filesystem-specific helpers such as temporary or nonexistent paths and cleanup wrappers.

## Integration Points
DejaGNU directives set the execution mode: `dg-do run { target c++17 `, `dg-require-filesystem-ts "" `. The test is integrated into the filesystem TS gating used by libstdc++ to skip unsupported targets.

## Risks
Filesystem behavior can vary across kernels and filesystems, especially around permissions, symlink support, special files, timestamps, and current-directory handling. Cleanup failures can leave behind state that perturbs later tests if the harness aborts early.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 17 `VERIFY` checks. Notable anchors: Test existing path (libstdc++/71036).; PR libstdc++/101510 create_directory on an existing symlink to a directory.
