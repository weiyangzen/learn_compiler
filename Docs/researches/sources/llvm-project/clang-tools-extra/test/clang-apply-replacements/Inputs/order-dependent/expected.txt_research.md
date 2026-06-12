# Research: sources/llvm-project/clang-tools-extra/test/clang-apply-replacements/Inputs/order-dependent/expected.txt

## Purpose
Expected stderr/stdout fixture for a negative clang-apply-replacements test.

## Important APIs/Data Structures
Plain text diagnostic lines describe new and existing replacements, file path placeholders, offsets, lengths, and replacement text.

## Control Flow
The driver test substitutes `$(path)`, captures clang-apply-replacements output from an expected failure, and compares it to this file with `diff -b`.

## Dependencies
Depends on the paired conflicting YAML files and exact diagnostic wording from replacement conflict detection.

## Integration Points
Locks down user-visible diagnostics for overlap or order-dependent insertion conflicts.

## Risks
Diagnostic wording, ordering, path normalization, or replacement sorting changes require updating this fixture.

## Test/Build Signals
Pass signal is byte/blank-insensitive diff agreement with tool output.
