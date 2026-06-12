# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/operations/permissions.cc

## Purpose
This file exercises `std::filesystem::permissions` and related overloads to confirm permission-bit updates. The test is written as a runtime conformance check for libstdc++'s filesystem implementation.

## Important APIs/Data Structures
Key surfaced names in this file include `perms`, `perm_options`, `nonexistent_path`, `permissions`, `code`, `path1`.
The include set shows the test boundary: `<filesystem>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>`.

## Control Flow
`main()` drives the test by calling test01, test02, test03, test04, test05. Those helpers build representative inputs, evaluate 24 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. `testsuite_fs.h` provides filesystem-specific helpers such as temporary or nonexistent paths and cleanup wrappers.

## Integration Points
DejaGNU directives set the execution mode: `dg-do run { target c++17 `, `dg-require-filesystem-ts "" `, `dg-xfail-if "permissions not supported" { *-*-mingw* `. The test is integrated into the filesystem TS gating used by libstdc++ to skip unsupported targets.

## Risks
Filesystem behavior can vary across kernels and filesystems, especially around permissions, symlink support, special files, timestamps, and current-directory handling. Cleanup failures can leave behind state that perturbs later tests if the harness aborts early.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 24 `VERIFY` checks. Notable anchors: C++17 30.10.14.26 Permissions [fs.op.permissions].
