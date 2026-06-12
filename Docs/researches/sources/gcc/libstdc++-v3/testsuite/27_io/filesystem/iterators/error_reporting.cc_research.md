# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/iterators/error_reporting.cc

## Purpose
This file exercises `std::filesystem` as part of directory iterator and recursive iterator traversal behavior for the C++17 filesystem library. The source comments frame it around `On some targets dirent::d_name is very small, but the OS allocates`; `a trailing char array after the dirent struct. Emulate that here.`. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::filesystem`.
- Key operations referenced in the file: `increment`, `pop`, `create_directories`, `copy`, `end`, `code`.
- Local helper types: `dirent`.
- Namespace aliases in play: `fs` -> `std::filesystem`, `fs` -> `std::filesystem`.
- Direct headers: `<filesystem>`, `<cerrno>`, `<stdio.h>`, `<stdlib.h>`, `<dirent.h>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`.
- Supporting structures/signals: `std::error_code` carries non-throwing failure results; `std::filesystem::filesystem_error` is inspected as the throwing error channel; filesystem helpers create disposable paths/files and normalize environment assumptions.

## Control Flow
The file organizes checks in `test01`, `test02`. `main` dispatches those helpers sequentially, so failures are localized to the helper that triggers a `VERIFY` or other assertion. Within that structure, `VERIFY` appears 10 time(s); 4 runtime branch(es) refine behavior by mode/platform; throwing and non-throwing paths are both exercised; helper routines such as `readdir` prepare data or expose lower-level stream behavior.

## Dependencies
Header dependencies are `<filesystem>`, `<cerrno>`, `<stdio.h>`, `<stdlib.h>`, `<dirent.h>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`. DejaGNU directives require `{ dg-do run { target { c++17 } } }`; `{ dg-require-filesystem-ts "" }`. Conditional compilation or ABI gates mention `__cpp_exceptions`. `<testsuite_hooks.h>` supplies the `VERIFY` macro used as the observable oracle. `<testsuite_fs.h>` contributes disposable filesystem fixtures such as temporary paths and scoped files.

## Integration Points
The file integrates directly with the host filesystem through temporary directories, files, symlinks, permissions, and error codes, so it probes library code at the OS boundary. Testsuite filesystem helpers are used to isolate path creation and cleanup without broad project context.

## Risks
Filesystem regressions are high-impact because they cross into OS-dependent behavior: wrong error codes, incomplete cleanup, recursive copy mistakes, and permission/symlink mishandling are all plausible failure modes. Where both exception and `error_code` paths are exercised, divergence between the two reporting channels is a specific risk.

## Test/Build Signals
The source declares its harness requirements with `{ dg-do run { target { c++17 } } }`; `{ dg-require-filesystem-ts "" }`. Runtime success is measured primarily with `VERIFY` (10 call(s)). Feature/ABI/platform gating is visible through `__cpp_exceptions`. Cleanup work such as `remove`, `remove_all`, or scoped fixtures is part of the pass signal, because leaked files would indicate incomplete test teardown.
