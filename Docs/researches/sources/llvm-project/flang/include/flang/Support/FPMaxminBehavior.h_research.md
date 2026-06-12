# Research: sources/llvm-project/flang/include/flang/Support/FPMaxminBehavior.h

## Purpose
Defines the shared option controlling how Flang lowers, folds, and otherwise treats floating-point max/min and maxloc/minloc/maxval/minval behavior.

## Important APIs/Data Structures
`FPMaxminBehavior` has `Legacy`, `Portable`, `Extremum`, and `ExtremeNum` modes. `parseFPMaxminBehavior(llvm::StringRef)` converts command-line spelling into the enum.

## Control Flow
The header declares parsing only. Consumers branch on the enum to choose compare/select, portable `maxnum` opportunities, IEEE maximum/minimum, or numeric maximum/minimum behavior.

## Dependencies
Depends on `llvm/ADT/StringRef`. It lives in `Fortran::common` so frontend options, lowering, and code generation can share the same type.

## Integration Points
Referenced by frontend codegen options and cross-tool pass pipeline configuration. It influences lowering/folding of floating-point extrema semantics.

## Risks
The enum documents `Legacy` as transitional. Changing defaults can alter numerical behavior and tests involving NaNs, signed zeros, and infinities.

## Test/Build Signals
Tests should cover option parsing and generated/folded behavior for extrema with NaNs, signed zeros, `-fno-signed-zeros`, and `-fno-honor-nans`. Build coverage comes from option and lowering consumers.
