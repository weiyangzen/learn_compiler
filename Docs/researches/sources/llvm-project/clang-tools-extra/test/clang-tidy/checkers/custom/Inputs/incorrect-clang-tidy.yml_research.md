# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/custom/Inputs/incorrect-clang-tidy.yml

## Purpose
This YAML fixture provides invalid custom-query configuration for parser/error tests. It is consumed by nearby `custom` clang-tidy query tests rather than compiled directly, and its focused coverage is bad `let` bindings, invalid matcher syntax, unknown constructs, and configuration diagnostics.

## Important APIs/Data Structures
The top-level structure is `CustomChecks`, containing configured check entries. Check names present here: `test-let-bind-invalid-1`, `vd`, `test-let-bind-invalid-2`, `vd`, `test-let-bind-valid`, `vd`. Diagnostic levels present: `Warning`, `Warning`, `Warning`. The query payloads are AST matcher expressions stored as YAML block scalars.

## Control Flow
The file has no runtime control flow. During lit execution, `clang-tidy` loads it via `--config-file`, parses the custom query definitions, and either registers custom checks or emits configuration diagnostics before matching the companion C++ source.

## Dependencies
It depends on clang-tidy's custom query configuration loader and the AST matcher parser. It is referenced by the listed `custom/query*.cpp` tests through `%S/Inputs/...`.

## Integration Points
The integration point is the custom-check facility behind `custom-*` check names. The YAML entries determine which custom diagnostics the companion source files can assert with `CHECK-MESSAGES`.

## Risks
The fixture is sensitive to YAML indentation, block scalar formatting, matcher grammar changes, diagnostic wording, and the exact bound-node names expected by the custom check implementation. Invalid entries are intentional in the incorrect fixture and must continue to fail predictably.

## Test/Build Signals
This file contains 25 lines and no `RUN:` line of its own. Its build signal comes from the companion tests that pass it as `--config-file`; those tests assert custom-query diagnostics and, for the incorrect fixture, configuration error diagnostics.
