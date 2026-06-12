# Research: sources/llvm-project/flang/lib/Parser/parse-tree.cpp

## Purpose

`parse-tree.cpp` implements nontrivial behavior for parser AST nodes declared in `parse-tree.h`. It constructs and converts core Fortran parse-tree nodes, provides OpenMP directive and clause identity helpers, classifies OpenMP atomic and loop constructs, and supplies static OpenMP stylized-expression variable names.

## Important APIs and Data Structures

- Constructors and structural helpers include `ImportStmt`, `CommonStmt`, `DataRef`, `Expr` from `Designator` or `FunctionReference`, and `DoConstruct::GetLoopControl()`.
- Classification helpers include `Designator::EndsInBareName()`, `DoConstruct::{IsDoNormal,IsDoWhile,IsDoConcurrent}()`, `OpenMPAtomicConstruct::{GetKind,IsCapture,IsCompare}()`, and `OmpDirectiveName::IsExecutionPart()`.
- Conversion helpers include `FunctionReference::ConvertToArrayElementRef()`, `FunctionReference::ConvertToStructureConstructor()`, `ArrayElement::ConvertToStructureConstructor()`, `ArrayElement::ConvertToSubstring()`, and `StmtFunctionStmt::ConvertToAssignment()`.
- OpenMP identity helpers include `OmpDirectiveName::OmpDirectiveName(const Verbatim &)`, `OmpClause::Id()`, `OmpDirectiveSpecification::{Arguments,Clauses}()`, and `OmpTraitSelectorName`/`OmpTraitSetSelectorName` string conversions.
- Loop and stylized-expression helpers include `OpenMPLoopConstruct::{GetNestedLoop,GetNestedConstruct}()`, `OmpCombinerExpression::Variables()`, and `OmpInitializerExpression::Variables()`.

## Control Flow

The file mostly performs local transformations over tuple and variant-backed parse-tree nodes. `DataRef` folds a list of `PartRef` entries into nested `StructureComponent`, `ArrayElement`, and `CoindexedNamedObject` indirections. Function-reference and array-element conversions move actual arguments into expression or component-spec forms while preserving source ranges.

OpenMP clause identity is generated through LLVM's `OMP.inc` map by matching each `OmpClause` variant alternative to an `llvm::omp::Clause`. OpenMP directive execution-part eligibility is derived from LLVM directive categories with local exceptions for allocates, assumes, section-like subsidiary directives, and utility directives. Loop construct helpers search through nested Fortran blocks to find the first nested `DoConstruct` or `OpenMPLoopConstruct`.

## Dependencies

This file depends on `parse-tree.h`, Flang common idioms and indirection, OpenMP utilities, parser tools, user state declarations, LLVM OpenMP metadata and generated `OMP.inc`, and LLVM raw streams. Several routines assume parse-tree node tuple and variant layouts are stable.

## Integration Points

The OpenMP parser depends on `OmpDirectiveName`, `OmpClause::Id()`, atomic classification, directive execution-part eligibility, directive argument/clause accessors, and stylized-expression variable lists. Semantic analysis uses conversion helpers to reinterpret ambiguous syntax after name resolution, such as function references as array element references or structure constructors. Diagnostics and unparsing use source ranges and string conversion helpers.

## Risks

Many conversions move from parse-tree subobjects; callers must not use moved-from nodes afterward. `OmpClause::Id()` depends on generated LLVM OpenMP mappings and must stay synchronized with `OmpClause` variants. `OmpDirectiveName::IsExecutionPart()` contains local category exceptions that can become stale when LLVM adds or reclassifies directives. Static `CharBlock` initialization for stylized variable names relies on backing `std::string` storage with static lifetime.

## Test and Build Signals

Build signals include successful inclusion of `OMP.inc` and exhaustive matching of clause wrapper types. Behavioral signals include correct interpretation of `DO` loop controls, conversion of ambiguous calls and array elements during semantic resolution, accurate OpenMP atomic kind/capture/compare classification, correct execution-part filtering for OpenMP directives, and stable `omp_in`/`omp_out` and `omp_orig`/`omp_priv` variable names for declare-reduction parsing.
