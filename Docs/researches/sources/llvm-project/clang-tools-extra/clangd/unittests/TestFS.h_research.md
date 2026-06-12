# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/TestFS.h

## Purpose
This header declares fake filesystem and compilation-database utilities for clangd tests. It lets tests define file contents, overlay them on a virtual filesystem, and supply predictable compile commands.

## Important APIs/Data Structures
`MockFS` derives from `ThreadsafeFS` and stores `Files`, `Timestamps`, and `CurrentWorkingDirectory`. `MockCompilationDatabase` derives from `GlobalCompilationDatabase` and exposes `ExtraClangFlags`, optional base `CompileCommand`, and a `Mangler` hook. The header also declares `testRoot()` and `testPath()`.

## Control Flow
`MockFS::view()` returns a VFS view containing the configured files. `MockCompilationDatabase` answers compile-command and project-info queries using its configured state. Tests usually populate these objects, then pass them into parser, scheduler, or server components.

## Dependencies
The header depends on `GlobalCompilationDatabase.h`, `support/Path.h`, LLVM virtual filesystem support, clang tooling compile commands, and standard containers/function types.

## Integration Points
This is a foundational test harness header for clangd. It integrates with `TestTU`, `TUSchedulerTests`, URI tests, server tests, and any unit test that needs controlled file contents or compile-command lookup.

## Risks
Because it models production filesystem and compilation-database behavior only partially, tests can accidentally rely on simplifications not true in real projects. Timestamp handling, current-working-directory behavior, and command mangling are common places for mismatch.

## Test/Build Signals
The header's signal is successful use throughout the clangd unit-test target. Failures usually appear as parser setup errors, missing virtual files, changed `ThreadsafeFS`/`GlobalCompilationDatabase` interfaces, or inconsistent test paths.
