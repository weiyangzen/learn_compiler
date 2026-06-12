# Research: sources/llvm-project/flang/lib/Evaluate/variable.cpp

## Purpose

`variable.cpp` implements evaluator-side designator data structures and operations for variables, array sections, substrings, coarrays, complex parts, procedure references, descriptor inquiries, ranks, coranks, character lengths, base/last-symbol access, and equality. It is the concrete behavior behind many expression nodes declared in `variable.h`.

## Important APIs and Data Structures

- `Triplet` stores optional lower/upper subscript expressions plus a stride that defaults to one.
- `CoarrayRef` stores a base `DataRef`, cosubscripts, and optional `STAT=`, `TEAM=`, and `NOTIFY=` expressions.
- `Substring` stores either a `DataRef` or static data pointer plus optional bounds; it implements `Fold()` for constant substrings.
- `DescriptorInquiry` represents runtime descriptor fields such as length, rank, lower bound, extent, and related per-dimension data.
- Designator classes expose `LEN()`, `Rank()`, `Corank()`, `GetBaseObject()`, `GetFirstSymbol()`, `GetLastSymbol()`, `GetType()`, and equality operators.
- Symbol comparison helpers treat dummy arguments in corresponding positions as equivalent for interface characteristic comparisons.

## Control Flow

Triplet and substring constructors normalize omitted bounds by storing absent optionals and defaulting stride/lower bound on access. `Substring::upper()` derives the default upper bound from the base character length or static data size. `Substring::Fold()` folds upper and lower bounds, canonicalizes empty ranges to `1:0`, tries to fold the parent to a constant character expression, and either returns a constant substring or warns/clamps out-of-range bounds when a constant length is known.

LEN dispatch starts with `SymbolLEN()`, which handles associate entities, dynamic character lengths, implied-length named constants from initializers, nonnegative length expressions, and descriptor length inquiries for descriptor-backed symbols outside derived-type scopes. Rank and corank dispatch recursively follows symbols, components, array refs, coarray refs, substrings, complex parts, and designators, with special handling for vector subscripts and coarray subobjects.

Base and symbol accessors preserve the first symbol of component chains while exposing the last selected symbol for type and descriptor queries. Equality operators compare structural fields but special-case symbol references so corresponding dummy arguments can compare equal across procedure interface contexts.

## Dependencies

This file depends on `flang/Evaluate/variable.h`, check-expression, folding, evaluator tools, parser character/message utilities, semantic scopes/symbols, and common idioms. It uses `DynamicType`, `StaticDataObject`, `IsDescriptor()`, `IsVariable()`, `IsScopeInvariantExpr()`, `GetScalarConstantValue()`, and parser diagnostics.

## Integration Points

The designator APIs are consumed by shape analysis, semantic expression checking, folding, type conversion, descriptor inquiry generation, diagnostics, and lowering preparation. `shape.cpp` relies on ranks, coranks, bounds, and descriptor inquiries; `tools.cpp` uses variable/pointer classification and symbol extraction; `static-data.cpp` supplies literal character storage used by substring folding and LEN.

## Risks

Substring folding mutates bounds while folding and warning, so callers must be prepared for canonicalized expressions. Descriptor inquiry constructors assert that the base symbol really has descriptor representation and that dimensions are valid, with a separate assumed-rank allowance in the move constructor. Corank logic must preserve Fortran rules for coarray components and vector-valued subscripts. Equality is intentionally not pure pointer identity for all symbols because procedure characteristic comparison needs dummy-position equivalence.

## Test and Build Signals

Build signals are successful compilation of `FortranEvaluate` and all variable template instantiations. Behavioral signals include correct substring constant folding and bounds warnings, LEN for static literals and dynamic characters, descriptor inquiries for deferred/nonconstant characters, rank/corank for components, array sections, coarray refs, vector subscripts, equality of corresponding dummy-bound expressions, and assertion-free descriptor inquiry construction in valid cases.
