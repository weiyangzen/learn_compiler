# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/pass-by-value-macro-header.cpp

## Purpose
This test verifies `modernize-pass-by-value` include insertion when an existing include is produced through a macro-defined header name.

## Important APIs/Data Structures
- RUN compiles with `-isystem %S/../Inputs/Headers`.
- Macro `HEADER` expands to `<./a.h>` and is used in `#include HEADER`.
- Struct `B` has a constructor `B(const A &a) : a(a) {}` expected to become pass-by-value with `std::move`.

## Control Flow
The preprocessor includes `a.h` through the macro, then the check rewrites the constructor and inserts `<utility>` for `std::move`. The test ensures include insertion does not get confused by the macro include.

## Dependencies
It depends on the shared test header directory containing `a.h`, and on C++ move support through the check's fix-it.

## Integration Points
This integrates pass-by-value with include insertion, macro-expanded include directives, and system include paths.

## Risks
The check could fail to add `<utility>`, add it in the wrong place, or attempt to rewrite the macro include. Constructor fix safety is tied to availability of `std::move`.

## Test/Build Signals
Passing requires `#include <utility>` in fixes and the constructor rewrite to `B(A a) : a(std::move(a)) {}`.
