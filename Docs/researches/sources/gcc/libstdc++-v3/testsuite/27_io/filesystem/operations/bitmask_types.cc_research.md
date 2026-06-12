# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/operations/bitmask_types.cc

## Purpose
This file exercises `std::filesystem` as part of filesystem operation semantics and error handling for the C++17 filesystem library. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::filesystem`.
- Namespace aliases in play: `fs` -> `std::filesystem`.
- Direct headers: `<filesystem>`.

## Control Flow
The file organizes checks in `test_copy_options`, `test_perms`, `test_perm_options`, `test_directory_options`. No runtime driver is required beyond compilation; the test passes by forming the required types/expressions. Within that structure, `static_assert` appears 4 time(s).

## Dependencies
Header dependencies are `<filesystem>`. DejaGNU directives require `{ dg-do compile { target c++17 } }`.

## Integration Points
The file integrates directly with the host filesystem through temporary directories, files, symlinks, permissions, and error codes, so it probes library code at the OS boundary.

## Risks
Filesystem regressions are high-impact because they cross into OS-dependent behavior: wrong error codes, incomplete cleanup, recursive copy mistakes, and permission/symlink mishandling are all plausible failure modes.

## Test/Build Signals
The source declares its harness requirements with `{ dg-do compile { target c++17 } }`. Compile-time conformance is also checked with `static_assert` (4 use(s)).
