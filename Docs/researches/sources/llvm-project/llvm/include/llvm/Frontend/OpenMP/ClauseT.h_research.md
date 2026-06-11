# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/ClauseT.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/ClauseT.h`
- Purpose: large generic template library modeling OpenMP clauses in a frontend-neutral, spec-shaped form suitable for clang/flang/shared IR use.
- Structural convention: each clause type declares one of `EmptyTrait`, `WrapperTrait`, `TupleTrait`, `UnionTrait`, or `IncompleteTrait`; generic `operator==` overloads dispatch based on those traits.
- Foundational types: object abstraction `ObjectT`, various common spec concepts in `tomp::type` (`StylizedInstanceT`, `DefinedOperatorT`, iterators, mappers, reduction identifiers, memory order, dependence types, etc.).
- Clause coverage: dozens of clause templates under `tomp::clause`, including complete forms (`MapT`, `ScheduleT`, `ReductionT`, `DeviceT`, etc.) and explicit placeholders for incomplete 6.0-era clauses (`ApplyT`, `InteropT`, `MemscopeT`, etc.).
- Aggregation: `EmptyClausesT`, `IncompleteClausesT`, `TupleClausesT`, `UnionClausesT`, `WrapperClausesT`, and `ExtensionClausesT` are merged into `UnionOfAllClausesT`; `ClauseT` wraps the resulting variant with an `llvm::omp::Clause id`; `DirectiveWithClauses` pairs a directive ID with a clause list.
- Dependencies: generated `OMP.h`, LLVM ADTs, `raw_ostream`, `ErrorHandling`, `optional`, `tuple`, `variant`, traits utilities.
- Integration role: this is a shared semantic container layer, not parser code. Frontends instantiate it with their own `Type`, `Id`, and `Expr` representations, plus optional extra clause variants.
- Risks/study notes: many placeholders are intentionally incomplete, so consumers must not assume full OpenMP 6.0 semantic coverage; macro-based enum-conversion helpers are convenient but easy to misuse because mappings are space-separated, not comma-separated.
