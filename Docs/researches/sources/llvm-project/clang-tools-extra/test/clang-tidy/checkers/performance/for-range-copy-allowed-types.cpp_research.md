# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/for-range-copy-allowed-types.cpp
## Purpose
This source is a clang-tidy test asset for `performance-for-range-copy`. It exercises detection and fix-it behavior for range-for loop variables that copy elements when reference binding would avoid per-iteration work. This variant configures allowed type patterns, so it documents which copies are intentionally exempt and which non-allowed type still emits a diagnostic. The file has 158 source lines, 1 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-for-range-copy`
- Key classes/structs: `struct Iterator {`, `struct View {`, `struct SmartPointer {`, `struct smart_pointer {`, `struct SmartPtr {`, `struct smart_ptr {`, `struct SmartReference {`, `struct smart_reference {`, `struct SmartRef {`, `struct smart_ref {`
- Representative functions: `begin`, `end`, `negativeSmartPointer`, `negative_smart_pointer`, `negativeSmartPtr`, `negative_smart_ptr`, `negativeSmartReference`, `negative_smart_reference`, `negativeSmartRef`, `negative_smart_ref`
Representative declarations and stubs used by the matcher include:
- `template <typename T>`
- `void operator++() {}`
- `const T& operator*() {`
- `static T* TT = new T();`
- `bool operator!=(const Iterator &) { return false; }`
- `typedef const T& const_reference;`
- `typedef typename T::const_reference const_reference;`
- `template <typename T> struct SomeComplexTemplate {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:13: warning: loop variable is copied but only used as const reference; consider making it a const reference [performance-for-range-copy]`
- `fix: for (const auto& O : View<Iterator<OtherType>>()) {`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-for-range-copy`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-for-range-copy %t -- \`; `-config="{CheckOptions: {performance-for-range-copy.AllowedTypes: '[Pp]ointer$;[Pp]tr$;[Rr]ef(erence)?$;qualified::Type;::fully::QualifiedType'}}" \`; `-- -fno-delayed-template-parsing`
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
