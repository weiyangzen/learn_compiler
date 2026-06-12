# Research: sources/llvm-project/flang/include/flang/Evaluate/characteristics.h

## Purpose
This file declares procedure and entity characteristic data structures used to compare, validate, and describe Fortran interfaces.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type raw_ostream`
- `type Procedure`
- `type TypeAndShape`
- `type DummyDataObject`
- `type DummyProcedure`
- `type AlternateReturn`
- `type DummyArgument`
- `type FunctionResult`
- `function Distinguishable`
- `function DistinguishableOpOrAssign`
- `function ShapesAreCompatible`
- `function AcquireLEN`

## Control Flow
Semantic characterization starts from symbols, declarations, expressions, or arguments; the resulting structures compare type, shape, attributes, procedure dummy lists, and function results for compatibility.

## Dependencies
Direct source dependencies include:
- `"common.h"`
- `"expression.h"`
- `"shape.h"`
- `"tools.h"`
- `"type.h"`
- `"flang/Common/enum-set.h"`
- `"flang/Common/idioms.h"`
- `"flang/Common/indirection.h"`
- `"flang/Parser/char-block.h"`
- `"flang/Semantics/symbol.h"`
- `"flang/Support/Fortran-features.h"`
- `"flang/Support/Fortran.h"`

## Integration Points
This file integrates with the evaluate and semantics layers, especially expression folding, interface checking, procedure calls, and user diagnostics.

## Risks
These declarations encode Fortran interface compatibility rules, so small semantic changes can affect overload resolution, procedure compatibility, and diagnostics across the compiler.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
