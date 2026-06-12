# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/operations/all.cc

## Purpose
This file exercises `std::filesystem` as part of filesystem operation semantics and error handling for the C++17 filesystem library. The source comments frame it around `C++17 30.10.15 Filesystem operation functions [fs.op.funcs]`. It also acts as a regression guard for `[fs.op.funcs]`. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::filesystem`.
- Key operations referenced in the file: `create_directory`, `create_directories`, `create_symlink`, `create_directory_symlink`, `copy`, `copy_file`, `copy_symlink`, `canonical`, `absolute`, `remove`, `remove_all`, `exists`.
- Direct headers: `<filesystem>`.
- Supporting structures/signals: `std::error_code` carries non-throwing failure results.

## Control Flow
The control flow is intentionally minimal and depends on successful compilation or a straight-line `main`. `main` executes the scenario directly without an additional harness layer.

## Dependencies
Header dependencies are `<filesystem>`. DejaGNU directives require `{ dg-options "-fno-inline" }`; `{ dg-do link { target c++17 } }`; `{ dg-require-filesystem-ts "" }`.

## Integration Points
The file integrates directly with the host filesystem through temporary directories, files, symlinks, permissions, and error codes, so it probes library code at the OS boundary.

## Risks
Filesystem regressions are high-impact because they cross into OS-dependent behavior: wrong error codes, incomplete cleanup, recursive copy mistakes, and permission/symlink mishandling are all plausible failure modes. The explicit issue references mean the file is guarding previously observed failures, so removing or weakening the scenario would re-open known bugs.

## Test/Build Signals
The source declares its harness requirements with `{ dg-options "-fno-inline" }`; `{ dg-do link { target c++17 } }`; `{ dg-require-filesystem-ts "" }`.
