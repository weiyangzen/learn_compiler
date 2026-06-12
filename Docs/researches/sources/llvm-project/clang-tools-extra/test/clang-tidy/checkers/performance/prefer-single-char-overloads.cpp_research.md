# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/prefer-single-char-overloads.cpp
## Purpose
This source is a clang-tidy test asset for `performance-prefer-single-char-overloads`. It checks string APIs where one-character string literals should use cheaper character overloads. The file has 153 source lines, 26 diagnostic expectation markers, 22 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-prefer-single-char-overloads`
- Key classes/structs: `struct StringRef {`, `struct NotStringRef {`
- Representative functions: `find`, `StringFind`, `FindTemplateDependent`, `FindTemplateDependent1`, `FindTemplateNonDependent`, `FindStr`, `Macros`, `STR_MACRO`, `SubstitutedTemplateType`
- Preprocessor entries: `#define STR_MACRO(str) str.find("A")`, `#define POS_MACRO(pos) std::string().find("A",pos)`
Representative declarations and stubs used by the matcher include:
- `namespace llvm {`
- `int find(const char *) const;`
- `int find(const char *);`
- `template <typename T> struct Wrapper {`
- `void StringFind() {`
- `template <typename T>`
- `int FindTemplateDependent(T value) {`
- `int FindTemplateDependent1(T pos) {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:12: warning: 'find' called with a string literal consisting of a single character; consider using the more efficient overload accepting a character [performance-prefer-single-char-overloads]`
- `message: [[@LINE-1]]:12: warning: 'find' called with a string literal`
- `message: [[@LINE-1]]:13: warning: 'rfind' called with a string literal`
- `fix: Str.find('a');`
- `fix: Str.find('a', 1);`

## Dependencies
- Direct includes/imports: `#include <string>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-prefer-single-char-overloads`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-prefer-single-char-overloads %t -- -- -fno-delayed-template-parsing`; `%check_clang_tidy -check-suffix=CUSTOM %s performance-prefer-single-char-overloads %t -- \`; `-config="{CheckOptions: \`; `{performance-prefer-single-char-overloads.StringLikeClasses: \`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
