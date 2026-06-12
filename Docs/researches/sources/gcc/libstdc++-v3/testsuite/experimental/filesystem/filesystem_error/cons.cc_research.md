# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/filesystem_error/cons.cc

## Purpose
- Checks the `filesystem_error` constructors, stored paths, and error-code payload propagation.

## Important APIs/Data Structures
- Filesystem TS APIs: filesystem_error, path
- Test functions: contains, test01, main

## Control Flow
- `main` drives the scenario by calling test01 in sequence.
- Runtime validation is assertion-driven, with 32 `VERIFY` checks guarding the expected states and values.

## Dependencies
- Direct includes: <experimental/filesystem>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-options "-lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }
- Link/runtime dependency: most filesystem TS tests add `-lstdc++fs`, require `USE_FILESYSTEM_TS`, and depend on host filesystem semantics through `testsuite_fs.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file sits on the boundary between libstdc++'s filesystem TS wrappers and the host operating system, so it validates both library mapping and OS-facing behavior.

## Risks
- Filesystem behavior is host-sensitive: permissions, symlinks, rename semantics, timestamps, and directory iteration can vary across targets and require XFAILs or target guards.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }
- Runtime assertion density: 32 `VERIFY` checks.
