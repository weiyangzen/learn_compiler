# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/operations/space.cc

## Purpose
- Checks `fs::space` returns plausible capacity and free-space values when the target supports the query.

## Important APIs/Data Structures
- Filesystem TS APIs: space_info, path, space
- Testsuite helpers: root_path, nonexistent_path
- Test functions: check, test01, test02, main

## Control Flow
- `main` drives the scenario by calling test01, test02 in sequence.
- Runtime validation is assertion-driven, with 5 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/filesystem>, <testsuite_fs.h>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }; // { dg-require-target-fs-space "" }
- Link/runtime dependency: most filesystem TS tests add `-lstdc++fs`, require `USE_FILESYSTEM_TS`, and depend on host filesystem semantics through `testsuite_fs.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file sits on the boundary between libstdc++'s filesystem TS wrappers and the host operating system, so it validates both library mapping and OS-facing behavior.

## Risks
- Filesystem behavior is host-sensitive: permissions, symlinks, rename semantics, timestamps, and directory iteration can vary across targets and require XFAILs or target guards.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }; // { dg-require-target-fs-space "" }
- Runtime assertion density: 5 `VERIFY` checks.
