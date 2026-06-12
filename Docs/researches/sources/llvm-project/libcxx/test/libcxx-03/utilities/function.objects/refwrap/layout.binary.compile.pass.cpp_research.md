# Research: sources/llvm-project/libcxx/test/libcxx-03/utilities/function.objects/refwrap/layout.binary.compile.pass.cpp

## Purpose
This file compile-checks the ABI layout effect of deprecated binary function-object base classes used by standard comparators. It belongs to the utility and function-object internals portion of the requested subset.

Source intent cues:
- ensure that binary_function always has the same ABI

## Important APIs/Data Structures
- standard API references: `std::less`, `std::greater`.
- local test types/classes: `S1`, `S2`.

Observed includes:
- `functional`

## Control Flow
There is no elaborate runtime flow; namespace-scope `static_assert` checks instantiate the relevant templates and fail compilation on ABI or trait regressions.

## Dependencies
Included headers/local helpers: `functional`.
Lit directives and feature gates: `// UNSUPPORTED: msvc`.

## Integration Points
Integrates with the libc++ lit suite for utility and function-object internals; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.

## Test/Build Signals
This is a compile-only pass test: success means the translation unit compiles under the listed lit constraints. Assertion/static assertion count observed in the source: `4`.

Lit/source directives:
- // UNSUPPORTED: msvc
