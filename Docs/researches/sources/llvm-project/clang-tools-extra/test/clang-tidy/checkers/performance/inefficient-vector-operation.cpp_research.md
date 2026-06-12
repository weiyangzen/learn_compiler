# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/inefficient-vector-operation.cpp
## Purpose
This source is a clang-tidy test asset for `performance-inefficient-vector-operation`. It checks loops that repeatedly grow vector-like containers without reserving capacity first. The file has 385 source lines, 19 diagnostic expectation markers, 19 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-inefficient-vector-operation`
- Key classes/structs: `class Foo {`, `class Bar {`, `class MessageLite {};`, `class Message : public MessageLite {};`, `class FooProto : public proto2::Message {`, `class BarProto : public proto2::Message {`, `struct StructWithFieldContainer {`
- Representative functions: `decltype`, `begin`, `end`, `Foo`, `Op`, `add_x`, `mutable_x`, `mutable_y`, `add_z`, `f`
Representative declarations and stubs used by the matcher include:
- `namespace std {`
- `typedef decltype(sizeof 0) size_t;`
- `template<class E> const E* begin(initializer_list<E> il);`
- `template<class E> const E* end(initializer_list<E> il);`
- `int Op(int);`
- `namespace proto2 {`
- `int *add_x(); // repeated int x;`
- `void add_x(int x);`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:7: warning: 'push_back' is called inside a loop; consider pre-allocating the container capacity before the loop`
- `message: :[[@LINE-1]]:7: warning: 'push_back' is called`
- `message: :[[@LINE-1]]:7: warning: 'emplace_back' is called`
- `fix: v0.reserve(10);`
- `fix: v1.reserve(10);`

## Dependencies
- Direct includes/imports: `#include <vector>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-inefficient-vector-operation`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s performance-inefficient-vector-operation %t -- \`; `-format-style=llvm \`; `-config='{CheckOptions: \`; `{performance-inefficient-vector-operation.EnableProto: true}}'`
- Expected diagnostic assertions: 5 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
