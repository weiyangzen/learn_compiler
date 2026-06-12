# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/filesystem_error/copy.cc

## Purpose
This file exercises `std::filesystem` as part of `std::filesystem::filesystem_error` construction/copying for the C++17 filesystem library. The source comments frame it around `PR libstdc++/83306`. It also acts as a regression guard for `PR libstdc++/83306`, `libstdc++/83306`. It targets the specialization implied by the source itself.

## Important APIs/Data Structures
- Primary type under test: `std::filesystem`.
- Key operations referenced in the file: `path1`, `path2`, `code`.
- Direct headers: `<filesystem>`, `<testsuite_hooks.h>`.
- Supporting structures/signals: string-view types appear in constructor/member coverage; `std::error_code` carries non-throwing failure results; `std::filesystem::filesystem_error` is inspected as the throwing error channel.

## Control Flow
The file organizes checks in `test01`, `test02`, `test03`. `main` dispatches those helpers sequentially, so failures are localized to the helper that triggers a `VERIFY` or other assertion. Within that structure, `VERIFY` appears 32 time(s); `static_assert` appears 2 time(s).

## Dependencies
Header dependencies are `<filesystem>`, `<testsuite_hooks.h>`. DejaGNU directives require `{ dg-do run { target c++17 } }`; `{ dg-require-filesystem-ts "" }`. Conditional compilation or ABI gates mention `_GLIBCXX_USE_CXX11_ABI`. `<testsuite_hooks.h>` supplies the `VERIFY` macro used as the observable oracle.

## Integration Points
The file integrates directly with the host filesystem through temporary directories, files, symlinks, permissions, and error codes, so it probes library code at the OS boundary.

## Risks
Filesystem regressions are high-impact because they cross into OS-dependent behavior: wrong error codes, incomplete cleanup, recursive copy mistakes, and permission/symlink mishandling are all plausible failure modes. The explicit issue references mean the file is guarding previously observed failures, so removing or weakening the scenario would re-open known bugs.

## Test/Build Signals
The source declares its harness requirements with `{ dg-do run { target c++17 } }`; `{ dg-require-filesystem-ts "" }`. Runtime success is measured primarily with `VERIFY` (32 call(s)). Compile-time conformance is also checked with `static_assert` (2 use(s)). Feature/ABI/platform gating is visible through `_GLIBCXX_USE_CXX11_ABI`.
