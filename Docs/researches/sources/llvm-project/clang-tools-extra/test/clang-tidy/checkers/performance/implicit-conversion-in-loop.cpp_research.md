# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/implicit-conversion-in-loop.cpp
## Purpose
This source is a clang-tidy test asset for `performance-implicit-conversion-in-loop`. It checks range-for loops where the loop variable type differs from the iterator reference type and therefore triggers implicit conversions each iteration. The file has 197 source lines, 12 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker IDs observed in diagnostics: `performance-implicit-conversion-in-loop`
- Key classes/structs: `struct Iterator {`, `struct RefIterator {`, `struct View {`, `class ImplicitWrapper {`, `class OperatorWrapper {`, `struct SimpleClass {`, `class ComplexClass {`
- Representative functions: `begin`, `end`, `SimpleClassIterator`, `SimpleClassRefIterator`, `ComplexClassIterator`, `ComplexClassRefIterator`, `ImplicitSimpleClassIterator`, `ImplicitSimpleClassRefIterator`, `ImplicitSimpleClassArray`, `ImplicitComplexClassIterator`
Representative declarations and stubs used by the matcher include:
- `template <typename T>`
- `void operator++();`
- `bool operator!=(const Iterator& other);`
- `bool operator!=(const RefIterator& other);`
- `int foo;`
- `typedef View<Iterator<SimpleClass>> SimpleView;`
- `typedef View<RefIterator<SimpleClass>> SimpleRefView;`
- `typedef View<Iterator<ComplexClass>> ComplexView;`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[@LINE-1]]:{{[0-9]*}}: warning: the type of the loop variable 'foo' is different from the one returned by the iterator and generates an implicit conversion; you can either change the type to the matching one ('const SimpleClass &' but 'const auto&' is always a valid option) or remove the reference to make it explicit that you are creating a new value [performance-implicit-conversion-in-loop]`
- `message: [[@LINE-1]]:{{[0-9]*}}: warning: the type of the{{.*'const SimpleClass &'.*}}`
- `message: [[@LINE-1]]:{{[0-9]*}}: warning: the type of the{{.*'const ComplexClass &'.*}}`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-implicit-conversion-in-loop`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-implicit-conversion-in-loop %t`
- Expected diagnostic assertions: 3 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
