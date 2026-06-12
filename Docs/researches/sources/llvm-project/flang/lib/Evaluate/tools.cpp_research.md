# Research: sources/llvm-project/flang/lib/Evaluate/tools.cpp

## Purpose

`tools.cpp` provides broad evaluator utilities for expression construction, numeric/logical/relational operation typing, conversions, variable and pointer classification, symbol collection, CUDA data-transfer analysis, diagnostics attachment, procedure compatibility, and several extension conversions. It is a utility hub used by semantic checking, folding, and expression rewriting.

## Important APIs and Data Structures

- Expression wrappers and extraction helpers: `AsGenericExpr()`, `Parenthesize()`, `ExtractDataRef()`, `ExtractSubstringBase()`, and unwrap helpers for whole symbols/components/coarrays.
- Variable/pointer classification: `IsVariableHelper`, `IsProcedureDesignator()`, `IsFunctionDesignator()`, `IsPointer()`, `IsProcedurePointer()`, `IsObjectPointer()`, `IsNullPointer*()`, `IsNullAllocatable()`, `IsAllocatableOrPointerObject()`, `IsAllocatableDesignator()`, and `MayBePassedAsAbsentOptional()`.
- Numeric APIs: `ConvertRealOperands()`, `ConstructComplex()`, `PromoteRealToComplex()`, `NumericOperation<OPR>()`, `Negation()`, `LogicalNegation()`, `Relate()`, `BinaryLogicalOperation()`, and `ConvertToType()`.
- Symbol analysis APIs: `GetSymbolVector()`, `GetSymbolVectors()`, `CollectSymbols()`, `CollectCudaSymbols()`, `GetLastTarget()`, `GetLastPointerSymbol()`, `HasVectorSubscript()`, `HasConstant()`, and `HasStructureComponent()`.
- Diagnostics/procedure helpers: `AttachDeclaration()`, `FindImpureCall()`, `CheckProcCompatibility()`, `CheckForCoindexedObject()`, and `CheckForSymbolMatch()`.
- Extension helpers include `DataConstantConversionExtension()`, `HollerithToBOZ()`, and `AreEquivalentInInterface()`.

## Control Flow

Numeric operation construction dispatches on the two operand alternatives in `Expr<SomeType>`. Homogeneous operands are promoted to a common kind; mixed real/integer operands convert integers to the real kind except for real exponentiation by integer. Complex mixed operations first try optimized rewrites when the complex parts are simple enough, otherwise they promote to complex. BOZ literals assume the other operand's type when allowed. Error arms emit contextual diagnostics and return no expression.

Conversion flow is target-type driven. Numeric categories use `ConvertToNumeric`, BOZ is accepted in integer/unsigned/real contexts, character conversion may add a `SetLength`, logical conversion only accepts logical expressions, and derived conversion requires TK compatibility. Relational and logical operations similarly use variant dispatch and kind promotion, with complex comparisons restricted to equality/inequality.

Symbol and CUDA analysis traverses expression trees with specialized traversal classes. CUDA helpers split component chains into symbol vectors and distinguish host, device, device-only, constants, and ignored subexpressions such as descriptor inquiries or subscripts. Procedure compatibility computes a structured error case from characterized left and right procedures, including purity, function/subroutine mismatch, explicit interface constraints, and function result compatibility.

## Dependencies

This file depends on evaluator expression, characteristics, traversal, and tools headers; parser messages; semantic tools and symbols; common type-kind utilities; and LLVM `StringSwitch`. It calls folding, dynamic type utilities, semantic predicates, procedure characterization, intrinsic attributes, CUDA data attributes, and parser diagnostic formatting.

## Integration Points

The utilities are used across semantic expression checking, folding, intrinsic argument conversion, assignment/pointer association checks, CUDA semantic checks, and diagnostics. `shape.cpp` uses safe-copy, symbol, and conversion helpers; `variable.cpp` shares designator/pointer classification; `type.cpp` supplies `DynamicType` compatibility used by conversion and procedure checks.

## Risks

`allowOperandDuplication` is deliberately false because rewriting complex arithmetic can duplicate expensive operands before lowering can eliminate them. Variant dispatch cases must preserve Fortran-specific BOZ, UNSIGNED, and complex operation rules. Pointer/null classification has to distinguish object pointers from procedure pointers and function results. CUDA symbol traversal intentionally skips subscripts and procedure calls, so changing traversal scope could affect implicit transfer diagnostics. Procedure compatibility emits partially formatted messages that callers must augment correctly.

## Test and Build Signals

Build signals are successful compilation of `FortranEvaluate` and semantic users of `tools.h`. Behavioral signals include correct type/kind promotion for arithmetic, complex constructors, BOZ conversion diagnostics, relational/logical operations, pointer/null/allocatable classification, procedure pointer association diagnostics, declaration attachment notes, CUDA implicit transfer detection, coindexed-object argument checks, Hollerith conversion, and interface-bound expression equivalence.
