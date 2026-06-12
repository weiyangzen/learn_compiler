# Research: sources/llvm-project/flang/include/flang/Evaluate/tools.h

## Purpose
This header is the main utility surface for inspecting, constructing, converting, and classifying Evaluate expressions and related semantic symbols. It bridges expression trees, shapes, semantics attributes, procedure compatibility, CUDA transfer analysis, and top-level operation introspection.

## Important APIs/data structures
Expression predicates and extractors include `IsVariable`, `GetCorank`, `IsCoarray`, `UnwrapExpr`, `UnwrapConvertedExpr`, `UnwrapProcedureRef`, `ExtractBareLenParameter`, `ExtractDataRef`, `ExtractNamedEntity`, `ExtractCoarrayRef`, `ExtractSubstring`, `ExtractComplexPart`, `UnwrapWholeSymbol...`, `GetFirstSymbol`, and `GetLastPointerSymbol`.

Construction/conversion helpers include `AsExpr`, `AsCategoryExpr`, `AsGenericExpr`, `Parenthesize`, `ConvertToType`, `ConvertTo`, `ConvertToKind`, `AsSameKindExprs`, `ConvertRealOperands`, `ConstructComplex`, `Combine`, `PromoteAndCombine`, `NumericOperation`, `Negation`, `Relate`, `PackageRelation`, and logical-operation packagers.

Semantic utilities cover symbol/attribute extraction, pointer/procedure/null tests, optional-argument absence, symbol-vector collection, declaration attachment, impure-call detection, safe-copy checks, scalar constant expansion, constant packaging, DATA conversion extensions, interface expression equivalence, coindexed-object diagnostics, CUDA symbol analysis, operation-code extraction, conversion stripping, and derived-type ancestor counts.

The file also declares many `Fortran::semantics` helpers used by Evaluate to avoid an opposite link dependency.

## Control flow
Most helpers recursively visit expression variants or designator trees. Conversion flows lift specific expressions into category/generic wrappers, choose dynamic kinds via `SearchTypes`, and promote operands before building operations. CUDA helpers collect symbols and classify transfer requirements from attributes and rank.

## Dependencies
The header depends on traversal, common enum/template/unwrap utilities, constants, expressions, shapes, types, parser messages, semantic attributes/scopes/symbols, arrays, optional, sets, traits, and utility.

## Integration points
This is the connective tissue for folding, semantic checks, assignment analysis, intrinsic lowering, DATA initialization, CUDA handling, diagnostics, and operation analysis. `fold.h` includes it for constant unwrapping.

## Risks
Because this header spans many concerns, small changes can have broad compile-time and semantic effects. Recursive extractors must carefully distinguish object pointers, procedure pointers, typeless nulls, substrings, complex parts, and coarrays. CUDA transfer logic depends on symbol collection accuracy and semantic attributes.

## Test/build signals
Tests should cover each extractor on generic and specific expressions, numeric promotion with BOZ and complex cases, procedure/null pointer predicates, symbol-vector ordering, declaration attachment, safe-copy decisions, scalar constant expansion with lower bounds, DATA conversion extensions, CUDA transfer classification, top-level operation detection, and semantics helper behavior.
