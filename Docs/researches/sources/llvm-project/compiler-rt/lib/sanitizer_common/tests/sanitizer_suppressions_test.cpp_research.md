# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_suppressions_test.cpp

## Purpose
This test validates sanitizer suppression pattern matching and suppression context parsing.

## Important APIs/Data Structures
It uses `TemplateMatch`, `SuppressionContext`, `Suppression`, and a list of test suppression types such as race, thread, mutex, signal, and called_from_lib.

## Control Flow
Pattern tests compare literal, wildcard, and anchored matching behavior. Fixture tests create a `SuppressionContext`, parse suppression strings with comments and malformed entries, search by type/template, check type registration, and cover a regression for buffer overflow in suppression parsing.

## Dependencies
The file depends on `sanitizer_suppressions.h`, GoogleTest, and `<string.h>`.

## Integration Points
Suppressions are user-facing controls for filtering sanitizer reports across runtime tools.

## Risks
Parsing behavior is sensitive to whitespace, comments, unknown types, and maximum buffer boundaries. Overly permissive matching could hide real reports; overly strict matching could break user suppressions.

## Test/Build Signals
Passing indicates suppression matching and parser behavior remain compatible with expected sanitizer suppression syntax and safety checks.
