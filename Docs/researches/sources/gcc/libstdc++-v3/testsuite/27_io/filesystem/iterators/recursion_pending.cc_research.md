# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/iterators/recursion_pending.cc

## Purpose
This file exercises `std::filesystem` as part of directory iterator and recursive iterator traversal behavior for the C++17 filesystem library. The source comments frame it around `recursion pending flag should be copied:`; `recursion pending flag should be copied:`. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::filesystem`.
- Key operations referenced in the file: `increment`, `pop`, `create_directory`, `is_regular_file`.
- Namespace aliases in play: `fs` -> `std::filesystem`.
- Direct headers: `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`.
- Supporting structures/signals: `std::error_code` carries non-throwing failure results; filesystem helpers create disposable paths/files and normalize environment assumptions.

## Control Flow
The file organizes checks in `test01`, `test02`, `test03`, `test04`. `main` dispatches those helpers sequentially, so failures are localized to the helper that triggers a `VERIFY` or other assertion. Within that structure, `VERIFY` appears 20 time(s); helper routines such as `create_dir` prepare data or expose lower-level stream behavior.

## Dependencies
Header dependencies are `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`. DejaGNU directives require `{ dg-do run { target c++17 } }`; `{ dg-require-filesystem-ts "" }`. `<testsuite_hooks.h>` supplies the `VERIFY` macro used as the observable oracle. `<testsuite_fs.h>` contributes disposable filesystem fixtures such as temporary paths and scoped files.

## Integration Points
The file integrates directly with the host filesystem through temporary directories, files, symlinks, permissions, and error codes, so it probes library code at the OS boundary. Testsuite filesystem helpers are used to isolate path creation and cleanup without broad project context.

## Risks
Filesystem regressions are high-impact because they cross into OS-dependent behavior: wrong error codes, incomplete cleanup, recursive copy mistakes, and permission/symlink mishandling are all plausible failure modes.

## Test/Build Signals
The source declares its harness requirements with `{ dg-do run { target c++17 } }`; `{ dg-require-filesystem-ts "" }`. Runtime success is measured primarily with `VERIFY` (20 call(s)). Cleanup work such as `remove`, `remove_all`, or scoped fixtures is part of the pass signal, because leaked files would indicate incomplete test teardown.
