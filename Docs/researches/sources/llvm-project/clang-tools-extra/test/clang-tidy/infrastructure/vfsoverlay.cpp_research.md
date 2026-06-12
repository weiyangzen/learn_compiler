# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/vfsoverlay.cpp

## Purpose
This file is a clang-tidy infrastructure test for virtual filesystem overlay support. It uses a compact source fragment plus lit/FileCheck directives to lock down command-line behavior, diagnostic filtering, suppression parsing, or fix/export behavior at the tool boundary rather than inside one checker implementation.

## Important APIs/Data Structures
- lit `RUN` pipeline with 2 command step(s), usually invoking `clang-tidy`, `%check_clang_tidy`, `%run_clang_tidy`, `FileCheck`, or shell helpers.
- FileCheck prefixes (CHECK) define expected stdout/stderr, rewritten source, YAML, or serialized diagnostic shape.
- Source includes: "not_real.h"

## Control Flow
- lit expands `%s`, `%t`, and helper substitutions, then executes the `RUN` lines in order.
- clang-tidy or a helper runs with focused checks/flags, sometimes after creating temporary inputs, configs, databases, response files, or symlinks.
- Output files, rewritten sources, exported fixes, or process failures are validated by FileCheck or shell predicates.

## Dependencies
- LLVM lit and `FileCheck` for command execution and assertions.
- The built `clang-tidy` executable and clang frontend diagnostics/check registry.
- LLVM YAML diagnostic export/import conventions used by clang-tidy fixes.
- Header dependencies are local test fixtures: "not_real.h".

## Integration Points
- Belongs to the clang-tools-extra clang-tidy infrastructure test suite under `sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure`.
- Exercises the clang-tidy check-selection layer and the bridge from clang diagnostics into clang-tidy diagnostic names.

## Risks
- Expected diagnostics are intentionally precise; line numbers, source offsets, wording, and check names can make this test brittle after frontend diagnostic changes.
- Path regexes and temporary-file names must remain portable across build directories and operating systems.

## Test/Build Signals
- Source size: 8 line(s). Directive counts: CHECK=1, RUN=2, UNSUPPORTED=1.
- Representative `RUN` command: `sed -e "s:INPUT_DIR:%S/Inputs/vfsoverlay:g" -e "s:OUT_DIR:%t:g" %S/Inputs/vfsoverlay/vfsoverlay.yaml > %t.yaml`.
- Contains 1 FileCheck assertion line(s), indicating executable verification rather than only fixture content.
