# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/boost/use-ranges-pipe.cpp

## Purpose
Tests the `boost-use-ranges` option that emits Boost range adaptor pipe syntax for reverse iterators.

## Important APIs/Data Structures
Uses fake Boost/std range helpers, `std::equal`, `boost::rbegin/rend`, and the range adaptor pipe form. Includes: `#include "fake_std.h"`. Representative declarations: `void stdLib() {`.

## Control Flow
The test sets `UseReversePipeSyntax: true`, then checks that a reverse-iterator algorithm call becomes a ranged call using pipe syntax instead of direct `boost::adaptors::reverse(...)` wrapping. The source has 18 lines, 5 CHECK directives, and 1 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Includes the same fake Boost/std inputs as the main use-ranges test and runs under `%check_clang_tidy` with custom config. RUN lines: `RUN: %check_clang_tidy -std=c++14-or-later %s boost-use-ranges %t -check-suffixes=,PIPE \` | `RUN:   -config="{CheckOptions: { \` | `RUN:     boost-use-ranges.UseReversePipe: true }}" -- -I %S/Inputs/use-ranges/` | `RUN: %check_clang_tidy -std=c++14-or-later %s boost-use-ranges %t -check-suffixes=,NOPIPE  -- -I %S/Inputs/use-ranges/`

## Integration Points
Documents option-specific fix-it behavior for the Boost checker. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
The pipe syntax fix requires both correct adaptor selection and include insertion. Source-range errors can easily leave invalid nested calls.

## Test/Build Signals
Build/test signal is the lit RUN command count (4) for clang-tidy. Fix-it behavior is asserted by 4 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 5 total CHECK lines.
