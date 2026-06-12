# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/tool-ignores-warnings.cpp

## Purpose
Verifies `clang-include-cleaner` suppresses unrelated compiler warnings during analysis.

## Important APIs/data structures
Defines an unused static function and invokes the tool with `-Wunused`, checking stderr/stdout with `FileCheck --allow-empty`.

## Control flow
The test runs the tool and asserts no `"unused function"` diagnostic appears.

## Dependencies
Depends on the CLI action's diagnostic suppression behavior, `clang-include-cleaner`, and `FileCheck`.

## Integration points
Validates `IncludeCleaner.cpp` logic that disables warnings because include-cleaner only cares about include-analysis findings.

## Risks
Diagnostic configuration changes can leak unrelated warnings, making tool output noisy and tests fail.

## Test/build signals
Absence of the unused-function warning is the primary signal.
