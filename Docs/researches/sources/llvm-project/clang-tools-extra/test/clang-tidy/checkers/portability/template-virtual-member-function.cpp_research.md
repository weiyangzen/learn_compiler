# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/template-virtual-member-function.cpp
## Purpose
This source is a clang-tidy test asset for `portability-template-virtual-member-function`. It checks template classes with virtual member functions whose instantiation behavior can be unspecified across toolchains. The file has 190 source lines, 14 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `portability-template-virtual-member-function`
- Key classes/structs: `struct CrossPlatformError {`, `struct NoError {`, `struct CrossPlatformError {};`, `struct CrossPlatformError<int, U>{`, `struct NoInstantiation {};`, `struct NoInstantiation<int, U>{`, `struct Base {`, `struct Derived : public Base<int> {`
- Representative functions: `used`, `unused`, `main`, `unused2`, `unused3`, `foo`, `test`
Representative declarations and stubs used by the matcher include:
- `namespace UninstantiatedVirtualMember {`
- `template<typename T>`
- `static void used() {}`
- `int main() {`
- `namespace UninstantiatedVirtualMembers {`
- `namespace UninstantiatedVirtualDestructor {`
- `namespace MultipleImplicitInstantiations {`
- `namespace SomeImplicitInstantiationError {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[#@LINE+1]]:18: warning: unspecified virtual member function instantiation`
- `message: [[#@LINE+1]]:5: note: template instantiated here`
- `message: [[#@LINE+2]]:18: warning: unspecified virtual member function instantiation`

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-template-virtual-member-function`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s portability-template-virtual-member-function %t`
- Expected diagnostic assertions: 8 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
