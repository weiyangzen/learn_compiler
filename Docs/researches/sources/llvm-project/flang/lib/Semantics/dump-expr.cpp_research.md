# Research: sources/llvm-project/flang/lib/Semantics/dump-expr.cpp

## Purpose
This file implements debugger-oriented dumping of Flang evaluate expression trees. It prints structured, indented descriptions of expression, designator, data-reference, procedure-designator, derived-type, and related nodes to an output stream through `DumpEvaluateExpr`.

## Important APIs/data structures
The implementation defines many `DumpEvaluateExpr::Show(...)` overloads for evaluate and semantic node types such as `CoarrayRef`, `BOZLiteralConstant`, `NullPointer`, `Symbol`, `StaticDataObject`, `ImpliedDoIndex`, `BaseObject`, `Component`, `NamedEntity`, `TypeParamInquiry`, `Triplet`, `Subscript`, `ArrayRef`, `DataRef`, `Substring`, `ParamValue`, `DerivedTypeSpec`, `StructureConstructor`, `Relational<SomeType>`, `ComplexPart`, `ActualArgument`, `ProcedureDesignator`, `SpecificIntrinsic`, and `DescriptorInquiry`.

Formatting is driven by `level_`, `whiteSpacePadding`, `GetIndentString()`, `Print()`, `Indent()`, and `Outdent()`. Public debugger entry points named `DumpEvExpr(...)` call `DumpEvaluateExpr::Dump(...)` for selected expression/designator/reference types.

## Control flow
Each `Show()` overload prints either a leaf label or an opening label, recursively shows child nodes, and then outdents. Symbols print their name and, if the ultimate symbol is an associate entity, recursively dump the associated expression. Procedure designators choose between component, symbol, or specific intrinsic display. Actual arguments display assumed-type dummy symbols when present, otherwise the unwrapped expression.

At the bottom, overloaded `DumpEvExpr()` functions provide simple externally discoverable entry points for debugger calls with common concrete expression types.

## Dependencies
The file includes `flang/Semantics/dump-expr.h`, which supplies the `DumpEvaluateExpr` class declaration and generic dump machinery. The implementation depends on evaluate node APIs, semantic `Symbol` and `DerivedTypeSpec` accessors, LLVM string/output utilities, and standard string literal support made available by the header or surrounding declarations.

## Integration points
This code is primarily a developer/debugging aid rather than a semantic validation pass. It integrates with debugger workflows by providing stable free functions that can be called on in-memory evaluate expression objects. It also supports internal diagnostics or ad hoc tracing if `DumpEvaluateExpr::Dump()` is invoked directly.

## Risks
The dumper is manually maintained and may omit newly added evaluate node kinds unless the generic dump machinery covers them elsewhere. Indentation is capped by a fixed padding string, so very deep trees stop increasing visible indentation after the limit. Recursive associate-entity expression dumping could be noisy or problematic if malformed semantic state creates cycles.

## Test/build signals
Build success validates that all named evaluate types and accessors still match the header. Useful tests are mostly developer smoke tests: call `DumpEvExpr()` on representative expressions, array refs, data refs, substrings, and procedure designators, then verify output is nonempty and structurally indented. Because this is debugger support, regressions are most likely caught by compilation failures after evaluate tree API changes.
