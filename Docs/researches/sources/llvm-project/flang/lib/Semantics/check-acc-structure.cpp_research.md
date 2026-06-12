# Research: sources/llvm-project/flang/lib/Semantics/check-acc-structure.cpp

## Purpose
`check-acc-structure.cpp` implements OpenACC structural and clause validation for Flang semantics. It checks directive nesting, allowed clauses, clause grouping around `device_type`, routine/loop restrictions, atomic statement forms, declare-clause duplication, and selected expression/type requirements.

## Important APIs/data structures
The main class is `AccStructureChecker`, declared in `check-acc-structure.h` and derived from `DirectiveStructureChecker`. It uses directive context stack state inherited from the base checker plus local state `declareSymbols` and `loopNestLevel`.

Important data sets include `AccClauseSet` constants for clauses allowed after `device_type`, `routineMutuallyExclusiveClauses`, and reduction operator sets for integer, real, complex, and logical reductions. Helper methods include `IsComputeConstruct`, `IsLoopConstruct`, `getParentComputeConstruct`, `CheckNotInComputeConstruct`, `CheckNotInSameOrSubLevelLoopConstruct`, `getGangDimensionSize`, atomic check helpers, and multiple `Enter`/`Leave` handlers.

## Control flow
Entering an OpenACC construct pushes a directive context and records allowed clause sets; leaving it applies directive-specific restrictions and pops the context. Block and combined compute constructs check branch restrictions and allowed `device_type`-group clauses. Loop constructs validate `seq` conflicts and nested gang/worker/vector restrictions. Standalone constructs enforce required clauses and compute-region exclusions.

Clause `Enter` handlers first call `CheckAllowed`, then apply clause-specific checks such as one-per-device-type group, modifier restrictions, routine mutual exclusion, positive constant requirements, data modifier legality, reduction operator/type compatibility, and self-clause form. Atomic handlers inspect assignment statements and expression trees to classify update, write, read, and capture forms.

## Dependencies
The file depends on generated OpenACC enums and clause maps through the header, parser tools/tree nodes, evaluate tools, semantic symbol/type/tools APIs, resolve-name utilities, and LLVM OpenACC naming helpers. It also relies on expression information attached by earlier semantic phases.

## Integration points
The checker is part of semantic traversal as a `BaseChecker`. It assumes OpenACC constructs have already been canonicalized so associated loops are nested in ACC parse-tree nodes. It reads routine metadata from `SubprogramDetails::openACCRoutineInfos()` when checking calls inside loop regions.

## Risks
OpenACC rules are specification-version-sensitive and represented across many small handlers; new clauses or directives require updates in generated maps and custom logic. Atomic validation uses expression equality and top-level operation inspection, so complex rewrites or conversions can affect diagnostics. `declareSymbols` is cleared at module/subprogram entries and tracks duplicate declare objects by ultimate symbol, leaving common block checks as TODOs.

## Test/build signals
Tests should cover invalid clauses, duplicate clauses, `device_type` grouping, nested loop gang/worker/vector restrictions, routine calls inside ACC loops, declare duplicates, cache strided sections, atomic update/write/read/capture patterns, reduction operator/type combinations, and misplaced end directives. Build signals include successful compilation with generated `ACC.inc` and `ACC.h.inc`.
