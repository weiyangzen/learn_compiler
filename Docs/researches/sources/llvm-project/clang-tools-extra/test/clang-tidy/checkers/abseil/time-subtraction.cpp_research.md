# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/abseil/time-subtraction.cpp

## Purpose
Tests `abseil-time-subtraction`, which prefers subtracting `absl::Time` values before converting to a duration or integer representation.

## Important APIs/Data Structures
Uses `absl::Time`, `absl::Duration`, `absl::Hours/Minutes/Seconds/Milliseconds/Microseconds/Nanoseconds`, `absl::ToUnix*`, `absl::FromUnix*`, and `absl::ToInt64*` helpers. Includes: `#include "absl/time/time.h"`. Key macros include `#define SUB(z, t1) z - absl::ToUnixSeconds(t1)`, `#define MILLIS(t1) absl::ToUnixMillis(t1)`, `#define HOURS(z) absl::Hours(z)`, `#define SECONDS(z) absl::Seconds(z)`. Representative declarations: `void g(absl::Duration d);`; `void f() {`; `int x, y;`; `template<typename T>`; `void func(absl::Time t, T x) {`.

## Control Flow
The test covers duration constructors around Unix-time subtraction, scalar results from `x - ToUnix*(t)`, parenthesis placement under multiplication and division, function-call arguments, complex subexpressions, negative scale mismatches, macro cases, templates, and return statements. The source has 117 lines, 42 CHECK directives, and 21 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Includes the local Abseil time input header and runs through `%check_clang_tidy` in C++11-or-later mode. RUN lines: `RUN: %check_clang_tidy -std=c++11-or-later %s abseil-time-subtraction %t -- -- -I %S/Inputs`

## Integration Points
Connects the checker to Abseil time API modernization by validating both diagnostics and exact textual fixes across duration and integer conversion families. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Scale mismatches must not be rewritten. Parentheses and macro source locations are important because the replacement may change precedence or attempt to edit non-file tokens.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 21 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 42 total CHECK lines.
