# Research: sources/llvm-project/flang/include/flang/Evaluate/check-expression.h

## Purpose
This file declares expression predicates and checks for constantness, initialization, specification expressions, contiguity, statement functions, and symbol use.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type ContextualMessages`
- `type Scope`
- `function IsConstantExpr`
- `function IsScopeInvariantExpr`
- `function IsActuallyConstant`
- `function IsInitialDataTarget`
- `function IsInitialProcedureTarget`
- `function CheckRealWidening`
- `function NonPointerInitializationExpr`
- `function CheckSpecificationExpr`
- `macro FORTRAN_EVALUATE_CHECK_EXPRESSION_H_`

## Control Flow
Semantic clients call predicates with expressions, symbols, procedure references, or actual arguments; implementations inspect expression trees, folding context, and symbol metadata before returning booleans, optionals, diagnostics, or rewritten expressions.

## Dependencies
Direct source dependencies include:
- `"expression.h"`
- `"intrinsics.h"`
- `"type.h"`
- `<optional>`

## Integration Points
This file integrates with the evaluate and semantics layers, especially expression folding, interface checking, procedure calls, and user diagnostics.

## Risks
The predicates are used by semantic validation and folding; false positives or false negatives can accept invalid programs or reject valid initialization/specification expressions.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
