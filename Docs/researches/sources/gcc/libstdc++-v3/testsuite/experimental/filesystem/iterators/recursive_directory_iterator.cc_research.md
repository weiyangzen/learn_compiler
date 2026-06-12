# Research: sources/gcc/libstdc++-v3/testsuite/experimental/filesystem/iterators/recursive_directory_iterator.cc

## Purpose
- Broad runtime coverage for `recursive_directory_iterator`, including depth, recursion control, copying, and traversal semantics.

## Important APIs/Data Structures
- Filesystem TS APIs: recursive_directory_iterator, current_path, perms, directory_options
- Testsuite helpers: nonexistent_path, permissions_are_testable
- Test functions: test01, test02, test03, test04, test05, test06, main

## Control Flow
- `main` drives the scenario by calling test01, test02, test03, test04, test05, test06 in sequence.
- Most validation is embedded in 2 `static_assert` checks, so success is equivalent to the compiler accepting the trait or constraint result.

## Dependencies
- Direct includes: <experimental/filesystem>, <testsuite_hooks.h>, <testsuite_fs.h>
- DejaGnu directives: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }
- Link/runtime dependency: most filesystem TS tests add `-lstdc++fs`, require `USE_FILESYSTEM_TS`, and depend on host filesystem semantics through `testsuite_fs.h`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- The file sits on the boundary between libstdc++'s filesystem TS wrappers and the host operating system, so it validates both library mapping and OS-facing behavior.

## Risks
- Filesystem behavior is host-sensitive: permissions, symlinks, rename semantics, timestamps, and directory iteration can vary across targets and require XFAILs or target guards.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-options "-DUSE_FILESYSTEM_TS -lstdc++fs" }; // { dg-do run { target c++11 } }; // { dg-require-filesystem-ts "" }
- Runtime assertion density: 47 `VERIFY` checks.
- Compile-time assertion density: 2 `static_assert` checks.
