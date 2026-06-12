# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/operations/permissions.cc

## Purpose
- Exercises `fs::permissions` and permission-bit mutations, with expected target-specific exclusions.

## Important APIs/Data Structures
- Filesystem TS APIs: perms, filesystem_error
- Testsuite helpers: nonexistent_path, scoped_file
- Test functions: test01, test02, test03, test04, test05, main

## Control Flow
- `main` drives the scenario by calling test01, test02, test03, test04, test05 in sequence.
- Runtime validation is assertion-driven, with 21 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/filesystem>, <testsuite_fs.h>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }; // { dg-xfail-if "permissions not supported" { *-*-mingw* } }
- Link/runtime dependency: most filesystem TS tests add `-lstdc++fs`, require `USE_FILESYSTEM_TS`, and depend on host filesystem semantics through `testsuite_fs.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file sits on the boundary between libstdc++'s filesystem TS wrappers and the host operating system, so it validates both library mapping and OS-facing behavior.

## Risks
- Filesystem behavior is host-sensitive: permissions, symlinks, rename semantics, timestamps, and directory iteration can vary across targets and require XFAILs or target guards.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }; // { dg-xfail-if "permissions not supported" { *-*-mingw* } }
- Runtime assertion density: 21 `VERIFY` checks.
