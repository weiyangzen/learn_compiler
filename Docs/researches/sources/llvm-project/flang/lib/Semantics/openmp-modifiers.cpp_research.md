# Research: sources/llvm-project/flang/lib/Semantics/openmp-modifiers.cpp

## Purpose

`openmp-modifiers.cpp` provides static descriptor data for OpenMP modifier parse-tree node types. Each descriptor records the modifier name, the OpenMP versioned properties that apply to it, and the clauses in which it is valid. The file is intentionally table-like and notes that these specializations are candidates for future generation.

## Important APIs/Data Structures

- `findVersion` selects the highest descriptor version not greater than the requested OpenMP version, clamping to known OpenMP versions from LLVM.
- `OmpModifierDescriptor::props(version)` returns the version-appropriate `OmpProperties`.
- `OmpModifierDescriptor::clauses(version)` returns the version-appropriate `OmpClauses`.
- `OmpModifierDescriptor::since(Clause id)` reports the first OpenMP version where a modifier applies to a clause, treating versions up to 4.5 as baseline `0`.
- Many `OmpGetDescriptor<parser::...>()` template specializations return function-local static descriptors for concrete parser modifier types.

## Control Flow

Descriptor lookup is compile-time-dispatched through template specialization. A caller asks for `OmpGetDescriptor<T>()`, receives a static `OmpModifierDescriptor`, and then queries properties or allowed clauses for a specific OpenMP version. Version selection is centralized in `findVersion`, so descriptors can list only version points where behavior changes.

Most control flow is data construction: each specialization returns a `desc` with a name, a map from version to properties such as `Required`, `Unique`, `Ultimate`, `Post`, or `Exclusive`, and a map from version to allowed LLVM OpenMP clauses. Examples include map modifiers, linear modifiers, dependence types, interop/init modifiers, mapper, reduction identifier/modifier, and OpenMP 6.x modifiers.

## Dependencies

This file depends on `flang/Semantics/openmp-modifiers.h`, parser OpenMP modifier node types from `parse-tree.h`, `llvm/Frontend/OpenMP/OMP.h` clause/version enumerations, `llvm::ArrayRef`, and standard `map`, `algorithm`, and `cassert`.

## Integration Points

- The header uses these descriptors in modifier validation logic for uniqueness, required modifiers, exclusivity, ordering, and allowed-clause checks.
- Semantic structure checks query specific descriptors directly for diagnostics and validation of OpenMP clauses.
- Parser type names are the dispatch key, so the file bridges parse-tree representation to LLVM OpenMP clause identifiers and version data.

## Risks

- Descriptor data is hand-maintained. Incorrect version numbers, missing clauses, or wrong properties can silently accept invalid OpenMP syntax or reject valid syntax.
- `findVersion` handles empty or too-new/too-old maps gracefully, but that can hide incomplete descriptor data by selecting a fallback version.
- `since` returns `0` for versions up to 4.5, which is a diagnostic convention; callers must not interpret it as a real OpenMP version.
- Parser node changes require matching specialization updates. Missing specializations would surface as compile/link failures only when instantiated.
- Some modifiers change semantics across OpenMP versions, such as `delete`, `map-type`, `map-type-modifier`, `interop-type`, `step-simple`, and `variable-category`; these are high-risk entries for versioned conformance.

## Test/Build Signals

Primary signals are OpenMP semantic tests for modifier placement, duplicate modifiers, required modifiers, mutually exclusive modifiers, version gating, and clause-specific validity across `-fopenmp-version` settings. Build signals include template instantiation failures when a parser modifier type lacks a descriptor. Diagnostic tests should check that modifier names from descriptors appear correctly in error messages.
