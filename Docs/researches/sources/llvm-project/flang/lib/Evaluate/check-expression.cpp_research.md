# Research: sources/llvm-project/flang/lib/Evaluate/check-expression.cpp

## Purpose

`check-expression.cpp` implements semantic predicates and validators over evaluated expression trees. It checks constant and scope-invariant expressions, initialization expressions, initial pointer targets, specification expressions, contiguity, statement-function restrictions, copy-in/copy-out needs, error expressions, and used-symbol collection.

## Important APIs and Data Structures

- `IsConstantExprHelper<INVARIANT>` implements `IsConstantExpr()` and `IsScopeInvariantExpr()`.
- `IsActuallyConstantHelper` detects expressions already folded to concrete constants or permitted null initializers.
- `IsInitialDataTargetHelper` validates static data pointer initialization targets.
- `SuspiciousRealLiteralFinder` and `CheckRealWidening()` warn about inexact widened real literals.
- `NonPointerInitializationExpr()` converts, folds, and validates non-pointer initialization.
- `CheckSpecificationExprHelper` enforces specification-expression restrictions.
- `IsContiguousHelper` implements tri-state contiguity reasoning.
- `StmtFunctionChecker`, `ActualArgNeedsCopy()`, and `CollectUsedSymbolValuesHelper` cover statement-function diagnostics, caller temporary decisions, and symbol-use analysis.

## Control Flow

Most checks use Evaluate traversal helpers. Constant-expression checking accepts named constants, implied-do indices, type parameters, pure intrinsic calls with constant arguments, selected branches of conditional expressions, and initial procedure targets while rejecting coarrays and known integer division by zero. Initialization first characterizes the target, checks widening, converts to the target type, folds, then verifies rank and shape conformance or emits targeted diagnostics. Specification-expression validation walks symbols, descriptors, inquiries, calls, components, array refs, and substrings with special handling for inquiry contexts. Contiguity analysis classifies constants, symbols, array sections, components, substrings, function results, and actual arguments as true, false, or unknown.

## Dependencies

The file depends on Evaluate check-expression, characteristics, intrinsics, tools, traverse, and type APIs plus semantic context, symbols, and semantic tools. It uses parser messages for diagnostics and language-feature controls for warnings or extensions.

## Integration Points

These predicates are used by declaration checking, folding, initialization processing, call lowering decisions, pointer initialization, specification expressions, statement functions, and dependency/use analysis. `ActualArgNeedsCopy()` connects expression semantics with ABI behavior for explicit and implicit interfaces. `CollectUsedSymbolValues()` supports analyses that need local variable and procedure pointer value dependencies.

## Risks

The checks are conservative and intentionally tri-state in places; returning true too often can accept invalid programs, while false or unknown can force unnecessary temporaries or diagnostics. Specification inquiry rules are subtle for local versus nonlocal objects, host association, optional dummies, deferred lengths, and elemental function results. The local source text contains a duplicated `} else {` in `IsActuallyConstantHelper::operator()(StructureConstructor)`, which is a build-breaking syntax risk if present in the active tree. Copy-in/out decisions depend on contiguity, polymorphism, coarray references, value and intent attributes, so regressions can cause ABI-visible wrong code.

## Test and Build Signals

Strong signals include semantic tests for constant expressions, type parameter values, named constant initializers, pointer initializers, specification expressions, inquiry intrinsics, contiguity of array sections and substrings, statement functions, and actual/dummy copy decisions. A direct compile of this file is important because the duplicated `else` would surface immediately as a syntax error. Runtime or lowering tests should verify that noncontiguous actuals and polymorphic differences trigger required temporaries.
