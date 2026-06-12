# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/ambiguous-smartptr-reset-call-custom-pointers.cpp
## Purpose
This source is a clang-tidy test asset for `readability-ambiguous-smartptr-reset-call`. It checks ambiguous `reset()` calls when both a smart pointer and its pointee expose reset operations. This custom-pointer variant configures `other_ptr` alongside `std::unique_ptr` to verify smart-pointer type matching. The file has 51 source lines, 8 diagnostic expectation markers, 4 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `readability-ambiguous-smartptr-reset-call`
- Key classes/structs: `struct other_ptr {`, `struct Resettable {`
- Representative functions: `reset`, `doSomething`, `Positive`, `Negative`
Representative declarations and stubs used by the matcher include:
- `template <typename T>`
- `void reset();`
- `void doSomething();`
- `void Positive() {`
- `void Negative() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-1]]:3: warning: ambiguous call to 'reset()' on a smart pointer with pointee that also has a 'reset()' method, prefer more explicit approach`
- `message: :[[@LINE-2]]:3: note: consider assigning the pointer to 'nullptr' here`
- `message: :[[@LINE-1]]:3: warning: ambiguous call to 'reset()' on a pointee of a smart pointer, prefer more explicit approach`
- `fix: u = nullptr;`
- `fix: (*u).reset();`

## Dependencies
- Direct includes/imports: `#include <memory>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on readability-check matcher configuration and fixture include behavior.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `readability-ambiguous-smartptr-reset-call`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s readability-ambiguous-smartptr-reset-call %t -- \`; `-config='{CheckOptions: \`; `{readability-ambiguous-smartptr-reset-call.SmartPointers: "::std::unique_ptr;::other_ptr"}}' \`; `--fix-notes`
- Expected diagnostic assertions: 4 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
