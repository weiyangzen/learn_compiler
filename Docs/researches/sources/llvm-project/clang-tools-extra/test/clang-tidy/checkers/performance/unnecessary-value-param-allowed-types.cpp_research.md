# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-value-param-allowed-types.cpp
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-value-param`. It checks parameters passed by value when a const reference or explicit move would avoid unnecessary copies. This variant configures allowed type patterns, so it documents which copies are intentionally exempt and which non-allowed type still emits a diagnostic. The file has 75 source lines, 1 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-unnecessary-value-param`
- Key classes/structs: `struct SmartPointer {`, `struct smart_pointer {`, `struct SmartPtr {`, `struct smart_ptr {`, `struct SmartReference {`, `struct smart_reference {`, `struct SmartRef {`, `struct smart_ref {`, `struct OtherType {`
- Representative functions: `negativeSmartPointer`, `negative_smart_pointer`, `negativeSmartPtr`, `negative_smart_ptr`, `negativeSmartReference`, `negative_smart_reference`, `negativeSmartRef`, `negative_smart_ref`, `positiveOtherType`, `negativeNotTooComplexRef`
Representative declarations and stubs used by the matcher include:
- `template <typename T> struct SomeComplexTemplate {`
- `typedef SomeComplexTemplate<int> NotTooComplexRef;`
- `void negativeSmartPointer(SmartPointer P) {`
- `void negative_smart_pointer(smart_pointer p) {`
- `void negativeSmartPtr(SmartPtr P) {`
- `void negative_smart_ptr(smart_ptr p) {`
- `void negativeSmartReference(SmartReference R) {`
- `void negative_smart_reference(smart_reference r) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:34: warning: the parameter 'O' of type 'OtherType' is copied for each invocation but only used as a const reference; consider making it a const reference [performance-unnecessary-value-param]`
- `fix: void positiveOtherType(const OtherType& O) {`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-value-param`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is sensitive to ABI-facing signatures, template instantiation, delayed parsing, include insertion, and move-vs-reference fix-it selection.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-unnecessary-value-param %t -- -config="{CheckOptions: {performance-unnecessary-value-param.AllowedTypes: '[Pp]ointer$;[Pp]tr$;[Rr]ef(erence)?$'}}" --`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
