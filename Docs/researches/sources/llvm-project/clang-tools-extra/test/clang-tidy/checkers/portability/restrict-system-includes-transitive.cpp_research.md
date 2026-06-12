# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/restrict-system-includes-transitive.cpp
## Purpose
This source is a clang-tidy test asset for `portability-restrict-system-includes`. It checks configured allow/deny policies for system includes, including glob and transitive include behavior. This strict-mode variant broadens string-concatenation detection into call arguments and nested concatenation expressions. The file has 24 source lines, 3 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `portability-restrict-system-includes`
- Representative functions: `main`
Representative declarations and stubs used by the matcher include:
- `int main() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: :1:1: warning: system include r.h not allowed, transitively included from {{.*}}`
- `message: :2:1: warning: system include t.h not allowed, transitively included from {{.*}}`

## Dependencies
- Direct includes/imports: `#include <transitive.h>`, `#include "transitive2.h"`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-restrict-system-includes`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. Include search order and header spelling are part of the contract, so moving fixtures between user and system paths can change diagnostics.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `rm -rf %t.dir/Headers`; `mkdir -p %t.dir/Headers`; `cp -r %S/Inputs/restrict-system-includes %t.dir/Headers/portability-restrict-system-includes`; `%check_clang_tidy -std=c++11 %s portability-restrict-system-includes %t \`
- Expected diagnostic assertions: 2 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
