# Research: sources/llvm-project/flang/lib/Semantics/check-acc-structure.h

## Purpose
`check-acc-structure.h` declares the OpenACC structure checker and its directive/clause set types.

## Important APIs/data structures
The header defines `AccDirectiveSet` and `AccClauseSet` as `common::EnumSet` specializations over LLVM OpenACC directive and clause enums. It includes generated `ACC.inc` data for directive-clause sets.

`AccStructureChecker` derives from `DirectiveStructureChecker<llvm::acc::Directive, llvm::acc::Clause, parser::AccClause, llvm::acc::Clause_enumSize>`. It declares visitor callbacks for OpenACC constructs, clauses, program units, DO constructs, calls, atomic forms, and generated clause `Enter` methods. Private helpers cover atomic validation, clause modifier checks, compute/loop classification, nesting restrictions, declare duplicate checks, and directive/clause name lookup.

## Control flow
The header defines traversal shape: entering constructs pushes/checks directive contexts, clause entries validate individual clauses, and leave callbacks enforce construct-level restrictions. Actual control flow is implemented in the `.cpp`.

## Dependencies
It includes `check-directive-structure.h`, parser parse tree definitions, `SemanticsContext`, LLVM `DenseMap`, and generated OpenACC enum headers. The generated include is essential for clause map construction in the checker constructor.

## Integration points
Semantic checker registration uses this class as the OpenACC structural validation visitor. It is coupled to `canonicalize-acc.cpp`, which prepares loop-associated construct structure.

## Risks
Generated OpenACC data must be available and synchronized with LLVM enum values. The broad visitor surface means parser node renames or new OpenACC grammar alternatives require declaration and implementation updates. The `declareSymbols` map stores raw `Symbol *` keys that are valid only as long as semantic symbol lifetimes are stable.

## Test/build signals
Compilation with generated OpenACC headers catches enum/map availability. Behavioral signals are OpenACC semantic diagnostics from `check-acc-structure.cpp`.
