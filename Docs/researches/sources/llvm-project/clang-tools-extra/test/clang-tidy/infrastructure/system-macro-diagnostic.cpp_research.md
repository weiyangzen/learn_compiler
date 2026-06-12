# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/system-macro-diagnostic.cpp

## Purpose
This file is a clang-tidy infrastructure test for system macro diagnostic reporting. It uses a compact source fragment plus lit/FileCheck directives to lock down command-line behavior, diagnostic filtering, suppression parsing, or fix/export behavior at the tool boundary rather than inside one checker implementation.

## Important APIs/Data Structures
- lit `RUN` pipeline with 3 command step(s), usually invoking `clang-tidy`, `%check_clang_tidy`, `%run_clang_tidy`, `FileCheck`, or shell helpers.
- FileCheck prefixes (CHECK-NO-SYSTEM-HEADERS, CHECK-SYSTEM-HEADERS) define expected stdout/stderr, rewritten source, YAML, or serialized diagnostic shape.
- Source includes: <mock_cstddef.h>
- Local source constructs include type D.

## Control Flow
- lit expands `%s`, `%t`, and helper substitutions, then executes the `RUN` lines in order.
- clang-tidy or a helper runs with focused checks/flags, sometimes after creating temporary inputs, configs, databases, response files, or symlinks.
- Output files, rewritten sources, exported fixes, or process failures are validated by FileCheck or shell predicates.

## Dependencies
- LLVM lit and `FileCheck` for command execution and assertions.
- The built `clang-tidy` executable and clang frontend diagnostics/check registry.
- Header dependencies are local test fixtures: <mock_cstddef.h>.

## Integration Points
- Belongs to the clang-tools-extra clang-tidy infrastructure test suite under `sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure`.
- Exercises the clang-tidy check-selection layer and the bridge from clang diagnostics into clang-tidy diagnostic names.

## Risks
- Expected diagnostics are intentionally precise; line numbers, source offsets, wording, and check names can make this test brittle after frontend diagnostic changes.

## Test/Build Signals
- Source size: 28 line(s). Directive counts: CHECK-NO-SYSTEM-HEADERS=1, CHECK-SYSTEM-HEADERS=1, FIXME=1, RUN=3.
- Representative `RUN` command: `clang-tidy -checks='-*,clang-diagnostic-invalid-offsetof,concurrency-mt-unsafe' -header-filter='.*' -system-headers=true %s -- -isystem %S/Inputs/system-headers 2>&1 | FileCheck -check-prefix=CHECK-SYSTEM-HEADERS %s`.
- Contains 2 FileCheck assertion line(s), indicating executable verification rather than only fixture content.
