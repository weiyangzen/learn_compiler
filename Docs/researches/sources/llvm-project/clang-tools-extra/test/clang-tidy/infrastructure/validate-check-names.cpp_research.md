# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/validate-check-names.cpp

## Purpose
This file is a clang-tidy infrastructure test for check-name validation diagnostics. It uses a compact source fragment plus lit/FileCheck directives to lock down command-line behavior, diagnostic filtering, suppression parsing, or fix/export behavior at the tool boundary rather than inside one checker implementation.

## Important APIs/Data Structures
- lit `RUN` pipeline with 1 command step(s), usually invoking `clang-tidy`, `%check_clang_tidy`, `%run_clang_tidy`, `FileCheck`, or shell helpers.

## Control Flow
- lit expands `%s`, `%t`, and helper substitutions, then executes the `RUN` lines in order.
- clang-tidy or a helper runs with focused checks/flags, sometimes after creating temporary inputs, configs, databases, response files, or symlinks.
- Output files, rewritten sources, exported fixes, or process failures are validated by FileCheck or shell predicates.

## Dependencies
- LLVM lit and `FileCheck` for command execution and assertions.
- The built `clang-tidy` executable and clang frontend diagnostics/check registry.

## Integration Points
- Belongs to the clang-tools-extra clang-tidy infrastructure test suite under `sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure`.
- Exercises the clang-tidy check-selection layer and the bridge from clang diagnostics into clang-tidy diagnostic names.

## Risks
- Expected diagnostics are intentionally precise; line numbers, source offsets, wording, and check names can make this test brittle after frontend diagnostic changes.
- Negative tests depend on specific failure modes and exit codes, not just textual output.

## Test/Build Signals
- Source size: 2 line(s). Directive counts: RUN=1.
- Representative `RUN` command: `clang-tidy -checks=* -list-checks | grep '^ ' | cut -b5- | not grep -v '^[a-zA-Z0-9_.\-]\+$'`.
- No local FileCheck assertions; validation occurs through another test that includes or references this file.
