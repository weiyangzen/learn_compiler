# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/export-diagnostics.cpp

## Purpose
This file is a clang-tidy infrastructure test for export-fixes YAML diagnostics and fix-it serialization. It uses a compact source fragment plus lit/FileCheck directives to lock down command-line behavior, diagnostic filtering, suppression parsing, or fix/export behavior at the tool boundary rather than inside one checker implementation.

## Important APIs/Data Structures
- lit `RUN` pipeline with 4 command step(s), usually invoking `clang-tidy`, `%check_clang_tidy`, `%run_clang_tidy`, `FileCheck`, or shell helpers.
- FileCheck prefixes (CHECK-MESSAGES, CHECK-YAML, CHECK-YAML-NEXT) define expected stdout/stderr, rewritten source, YAML, or serialized diagnostic shape.
- Exported-fixes YAML records diagnostic names, messages, notes, ranges, replacement edits, levels, and build-directory metadata.
- Local source constructs include type Foo.

## Control Flow
- lit expands `%s`, `%t`, and helper substitutions, then executes the `RUN` lines in order.
- clang-tidy or a helper runs with focused checks/flags, sometimes after creating temporary inputs, configs, databases, response files, or symlinks.
- Output files, rewritten sources, exported fixes, or process failures are validated by FileCheck or shell predicates.

## Dependencies
- LLVM lit and `FileCheck` for command execution and assertions.
- The built `clang-tidy` executable and clang frontend diagnostics/check registry.
- LLVM YAML diagnostic export/import conventions used by clang-tidy fixes.

## Integration Points
- Belongs to the clang-tools-extra clang-tidy infrastructure test suite under `sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure`.
- Exercises the clang-tidy check-selection layer and the bridge from clang diagnostics into clang-tidy diagnostic names.
- Exercises warning promotion policy shared by command-line flags and configuration.

## Risks
- Expected diagnostics are intentionally precise; line numbers, source offsets, wording, and check names can make this test brittle after frontend diagnostic changes.
- Path regexes and temporary-file names must remain portable across build directories and operating systems.
- Replacement tests can fail from unrelated formatting or overlapping-fix behavior changes.
- Negative tests depend on specific failure modes and exit codes, not just textual output.

## Test/Build Signals
- Source size: 111 line(s). Directive counts: CHECK-MESSAGES=10, CHECK-YAML=1, CHECK-YAML-NEXT=84, RUN=4.
- Representative `RUN` command: `grep -Ev "// *[A-Z-]+:" %s > %t-input.cpp`.
- Contains 95 FileCheck assertion line(s), indicating executable verification rather than only fixture content.
