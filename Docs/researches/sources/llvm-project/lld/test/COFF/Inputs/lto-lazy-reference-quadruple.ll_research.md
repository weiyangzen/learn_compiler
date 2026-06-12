# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-lazy-reference-quadruple.ll

## Purpose
i686 LTO module that defines `quadruple` using a floating constant and defines `f` calling external `dummy`. It tests lazy references introduced or preserved during LTO.

## Important APIs/Data Structures
Defines `double @quadruple(double)`, uses floating multiply by `4.0` with comment noting `__real@40800000`, declares `@dummy`, and defines `@f` calling `dummy`.

## Control Flow
LTO compiles the arithmetic function and call graph. The `dummy` reference can trigger lazy archive extraction, while the floating constant can create a COFF symbol-like constant reference on i686.

## Dependencies
Depends on i686 LLVM lowering of floating constants, bitcode archive lazy loading, and lld LTO symbol resolution.

## Integration Points
Paired with `lto-lazy-reference-dummy.ll` in tests that ensure LTO-emitted references are resolved from archives.

## Risks
Changing the constant or target triple may stop materializing the expected `__real@...` pattern. Removing the `dummy` call removes lazy extraction coverage.

## Test/Build Signals
Expected signals are successful LTO link, resolved `dummy`, and any FileCheck expectations around `__real@40800000` or archive extraction satisfied.

