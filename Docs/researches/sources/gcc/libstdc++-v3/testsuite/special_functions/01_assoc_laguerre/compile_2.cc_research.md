# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/01_assoc_laguerre/compile_2.cc

## Purpose
This is a compile-only smoke test for the C-compatible associated Laguerre declarations reachable through `<math.h>`.

## Important APIs/Data Structures
- `assoc_laguerre`
- `assoc_laguerref`
- `assoc_laguerrel`
- Local variables mirror the `<cmath>` compile test: `xf`, `xd`, `xl`, `n`, `m`.

## Control Flow
- `test01()` builds representative arguments and invokes the unqualified function names.
- No runtime assertions exist; the file passes if it compiles.

## Dependencies
- `<math.h>` for the C-style declarations.
- `__STDCPP_WANT_MATH_SPEC_FUNCS__` from the DejaGNU options to expose the extension.

## Integration Points
- This test checks that the global/C header form remains usable in addition to the `std::` overloads covered by `compile.cc`.
- It guards header-surface compatibility rather than implementation correctness.

## Risks
- It cannot detect numeric bugs.
- It assumes successful unqualified lookup is the compatibility contract worth preserving; that is narrower than full ABI validation.

## Test/Build Signals
- The file is marked `dg-do compile`, so translation success is the signal.
- The same feature macro gate is required as in the `<cmath>` variant.
