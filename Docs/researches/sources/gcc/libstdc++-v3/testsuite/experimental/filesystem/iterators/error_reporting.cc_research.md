# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/iterators/error_reporting.cc

## Purpose
- Forces `readdir` failures to verify that recursive iterator increment and pop report `EIO` correctly through both `error_code` and exception paths.

## Important APIs/Data Structures
- Filesystem TS APIs: recursive_directory_iterator, filesystem_error, create_directories, remove_all
- Testsuite helpers: nonexistent_path
- Local helper types: dirent
- Test functions: test01, test02, main

## Control Flow
- `main` drives the scenario by calling test01, test02 in sequence.
- Runtime validation is assertion-driven, with 10 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/filesystem>, <cerrno>, <stdio.h>, <stdlib.h>, <dirent.h>, <testsuite_hooks.h>, <testsuite_fs.h>
- DejaGnu directives: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target { c++11 } } }; // { dg-require-filesystem-ts "" }
- Link/runtime dependency: most filesystem TS tests add `-lstdc++fs`, require `USE_FILESYSTEM_TS`, and depend on host filesystem semantics through `testsuite_fs.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file sits on the boundary between libstdc++'s filesystem TS wrappers and the host operating system, so it validates both library mapping and OS-facing behavior.

## Risks
- Filesystem behavior is host-sensitive: permissions, symlinks, rename semantics, timestamps, and directory iteration can vary across targets and require XFAILs or target guards.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target { c++11 } } }; // { dg-require-filesystem-ts "" }
- Runtime assertion density: 10 `VERIFY` checks.
