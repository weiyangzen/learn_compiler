# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/std-allocator-const.cpp
## Purpose
This source is a clang-tidy test asset for `portability-std-allocator-const`. It checks standard-library containers instantiated with `const` value types that rely on non-portable libc++ extensions. The file has 68 source lines, 11 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `portability-std-allocator-const`
- Key classes/structs: `class flat_hash_set {};`, `class allocator {};`
- Representative functions: `simple`, `temp1`, `use_temp1`, `temp2`
Representative declarations and stubs used by the matcher include:
- `namespace absl {`
- `template <class K, class H = std::hash<K>, class Eq = std::equal_to<K>, class A = std::allocator<K>>`
- `template <class T>`
- `void simple(const std::vector<const char> &v, std::deque<const short> *d) {`
- `using my_vector = std::vector<const int>;`
- `using my_vector2 = my_vector;`
- `void temp1() {`
- `void use_temp1() { temp1<int>(); }`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: [[#@LINE-1]]:19: warning: container using std::allocator<const T> is a deprecated libc++ extension; remove const for compatibility with other standard libraries`
- `message: [[#@LINE-2]]:47: warning: container`
- `message: [[#@LINE-1]]:3: warning: container`

## Dependencies
- Direct includes/imports: `#include <deque>`, `#include <forward_list>`, `#include <list>`, `#include <set>`, `#include <stack>`, `#include <unordered_set>`, `#include <vector>`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-std-allocator-const`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy -std=c++11-or-later %s portability-std-allocator-const %t -- -- -fno-delayed-template-parsing`
- Expected diagnostic assertions: 4 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
