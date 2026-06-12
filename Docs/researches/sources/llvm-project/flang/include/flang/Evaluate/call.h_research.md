# Research: sources/llvm-project/flang/include/flang/Evaluate/call.h

## Purpose
This file declares evaluation-layer representations for actual arguments, procedure designators, procedure references, and function references.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type raw_ostream`
- `type Symbol`
- `type types`
- `type Component`
- `type IntrinsicProcTable`
- `type DummyArgument`
- `type Procedure`
- `type ActualArgument`
- `function ENUM_CLASS`
- `function AssumedType`
- `function DEFAULT_CONSTRUCTORS_AND_ASSIGNMENTS`
- `function Rank`

## Control Flow
Expression construction stores calls as actual arguments, procedure designators, procedure refs, and function refs; later semantic and formatting code unwraps variants and indirections to recover names, types, ranks, and call characteristics.

## Dependencies
Direct source dependencies include:
- `"common.h"`
- `"constant.h"`
- `"formatting.h"`
- `"type.h"`
- `"flang/Common/indirection.h"`
- `"flang/Common/reference.h"`
- `"flang/Parser/char-block.h"`
- `"flang/Semantics/attr.h"`
- `"flang/Support/Fortran.h"`
- `<optional>`
- `<vector>`

## Integration Points
This file integrates with the evaluate and semantics layers, especially expression folding, interface checking, procedure calls, and user diagnostics.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
