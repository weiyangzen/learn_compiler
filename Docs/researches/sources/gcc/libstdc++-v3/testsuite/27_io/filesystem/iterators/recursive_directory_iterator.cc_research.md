# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/iterators/recursive_directory_iterator.cc

## Purpose
This file exercises `std::filesystem` as part of directory iterator and recursive iterator traversal behavior for the C++17 filesystem library. The source comments frame it around `Test non-existent path.`; `Test empty directory.`. It also acts as a regression guard for `libstdc++/71005`, `libstdc++/71004`. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::filesystem`.
- Key operations referenced in the file: `increment`, `create_directory`, `create_directories`, `create_directory_symlink`, `remove_all`, `permissions`, `current_path`, `begin`, `end`.
- Namespace aliases in play: `fs` -> `std::filesystem`.
- Direct headers: `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`.
- Supporting structures/signals: `std::error_code` carries non-throwing failure results; filesystem helpers create disposable paths/files and normalize environment assumptions.

## Control Flow
The file organizes checks in `test01`, `test02`, `test03`, `test04`, `test05`, `test06`. `main` dispatches those helpers sequentially, so failures are localized to the helper that triggers a `VERIFY` or other assertion. Within that structure, `VERIFY` appears 47 time(s); `static_assert` appears 2 time(s); 1 runtime branch(es) refine behavior by mode/platform.

## Dependencies
Header dependencies are `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`. DejaGNU directives require `{ dg-do run { target c++17 } }`; `{ dg-require-filesystem-ts "" }`. Conditional compilation or ABI gates mention `NO_SYMLINKS`. `<testsuite_hooks.h>` supplies the `VERIFY` macro used as the observable oracle. `<testsuite_fs.h>` contributes disposable filesystem fixtures such as temporary paths and scoped files.

## Integration Points
The file integrates directly with the host filesystem through temporary directories, files, symlinks, permissions, and error codes, so it probes library code at the OS boundary. Testsuite filesystem helpers are used to isolate path creation and cleanup without broad project context.

## Risks
Filesystem regressions are high-impact because they cross into OS-dependent behavior: wrong error codes, incomplete cleanup, recursive copy mistakes, and permission/symlink mishandling are all plausible failure modes. The explicit issue references mean the file is guarding previously observed failures, so removing or weakening the scenario would re-open known bugs. Platform-conditioned branches show that behavior is not uniform across targets; assumptions that hold on POSIX may be invalid on MinGW or no-symlink configurations.

## Test/Build Signals
The source declares its harness requirements with `{ dg-do run { target c++17 } }`; `{ dg-require-filesystem-ts "" }`. Runtime success is measured primarily with `VERIFY` (47 call(s)). Compile-time conformance is also checked with `static_assert` (2 use(s)). Feature/ABI/platform gating is visible through `NO_SYMLINKS`. Cleanup work such as `remove`, `remove_all`, or scoped fixtures is part of the pass signal, because leaked files would indicate incomplete test teardown.
