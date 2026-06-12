# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/operations/last_write_time.cc

## Purpose
- Exercises `fs::last_write_time`, including round-trip updates and tolerance-aware comparisons.

## Important APIs/Data Structures
- Filesystem TS APIs: file_time_type, filesystem_error
- Testsuite helpers: nonexistent_path, scoped_file
- Test functions: test01, approx_equal, test02, main

## Control Flow
- `main` drives the scenario by calling test01, test02 in sequence.
- Runtime validation is assertion-driven, with 26 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/filesystem>, <limits>, <testsuite_fs.h>, <testsuite_hooks.h>, <stdio.h>
- DejaGnu directives: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }; // { dg-require-target-fs-lwt "" }
- Link/runtime dependency: most filesystem TS tests add `-lstdc++fs`, require `USE_FILESYSTEM_TS`, and depend on host filesystem semantics through `testsuite_fs.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file sits on the boundary between libstdc++'s filesystem TS wrappers and the host operating system, so it validates both library mapping and OS-facing behavior.

## Risks
- Filesystem behavior is host-sensitive: permissions, symlinks, rename semantics, timestamps, and directory iteration can vary across targets and require XFAILs or target guards.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }; // { dg-require-target-fs-lwt "" }
- Runtime assertion density: 26 `VERIFY` checks.
