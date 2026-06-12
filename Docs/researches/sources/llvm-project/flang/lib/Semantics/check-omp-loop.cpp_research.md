# Research: sources/llvm-project/flang/lib/Semantics/check-omp-loop.cpp

## Purpose

`check-omp-loop.cpp` implements OpenMP semantic checks for loop-associated constructs and loop-related clauses. It validates loop nesting, directive association, canonical loop sequences, affected loop depth, iteration-variable rules, SIMD nesting restrictions, `DISTRIBUTE`/`TEAMS` binding, `LINEAR` restrictions, `SCAN` reduction modifiers, and loop-specific clauses such as `ORDERED`, `DEPTH`, `SIZES`, `PERMUTATION`, and `LOOPRANGE`.

## Important APIs/Data Structures

- `AssociatedLoopChecker` is a local parse-tree walker that detects illegal `CYCLE` and `EXIT` statements targeting associated loops.
- `OmpStructureChecker::Enter/Leave(const parser::OpenMPLoopConstruct &)` manage directive context and run the main loop checks.
- `LoopSequence` models the loop sequence or nest in a construct body and supplies length, depth, rectangularity, and well-formedness information.
- `CheckNestedConstruct()` validates end-directive restrictions, compiler-directive placement, loop association type, canonical sequence/nest form, affected depth, rectangularity, and `DO CONCURRENT` limits.
- `CheckIterationVariables()` validates affected DO variables and conflicts with explicit data-sharing clauses.
- `CheckDistLinear()` limits `LINEAR` clause objects on distribute-combined constructs to associated loop iterators.
- `CheckScanModifier()` validates `REDUCTION(INS CAN)` list items against enclosed `SCAN` metadata.
- Clause handlers validate `DEPTH`, `ORDERED`, `LINEAR`, `SIZES`, `PERMUTATION`, and `LOOPRANGE`.

## Control Flow

When an OpenMP loop construct is entered, the checker pushes directive and clause context, validates optional end-directive matching, records SIMD and target-device nesting state, checks worksharing and teams/distribute nesting constraints, examines loop bodies for illegal branches, checks iteration variables, validates the nested loop model, checks associated-loop `EXIT`/`CYCLE` constraints, and applies directive-specific checks such as distribute linear restrictions.

`CheckNestedConstruct()` builds a `LoopSequence` from the construct body and selects validation based on LLVM's directive association metadata: loop nest versus loop sequence. It reports missing loops, noncanonical loops, insufficient depth/length, nonrectangular nests, and invalid end directives for label-DO sharing cases.

On leave, the checker performs delayed `inscan` reduction validation after enclosed `SCAN` constructs have had a chance to mark symbols, exits SIMD nesting if needed, and pops the directive context.

## Dependencies

- Includes `check-omp-structure.h` and `check-directive-structure.h`.
- Uses parser OpenMP utilities, parse-tree walking, source ranges, and block traversal helpers.
- Uses semantic OpenMP utilities and modifiers for clause interpretation, loop collection, and modifier validation.
- Uses symbol/type utilities for DSA, threadprivate, dummy, pointer, common block, assumed-size, Cray pointer, and integer checks.
- Uses LLVM OpenMP directive/clause metadata and `llvm::BitVector`.

## Integration Points

This file is central to OpenMP loop semantics. It relies on shared `OmpStructureChecker` state such as directive context, directive nests, device construct tracking, and construct stacks. It uses OpenMP table-generated metadata to decide directive associations and allowed clauses. It also consumes symbol flags set by earlier OpenMP/name-resolution stages, such as predetermined and explicit data-sharing attributes and scan flags.

## Risks

- Correctness depends on `LoopSequence` accurately modeling parser blocks and OpenMP loop-generating constructs.
- Version-dependent OpenMP rules are threaded through many helpers; new OpenMP versions can change directive association, clause legality, or modifier restrictions.
- The `AssociatedLoopChecker` tracks levels and construct names manually, so label/name edge cases need targeted tests.
- Delayed scan validation depends on symbol flags being set before `Leave(OpenMPLoopConstruct)`.
- `LINEAR` modifier behavior differs before and after OpenMP 5.2 and for `DECLARE SIMD`, increasing compatibility risk.

## Test/Build Signals

Tests should cover loop constructs with missing loops, noncanonical nests/sequences, collapse/ordered/depth requirements, rectangularity failures, `DO CONCURRENT` interactions, illegal `EXIT`/`CYCLE`, distribute inside/outside teams, `BIND(TEAMS)` requirements, SIMD nesting restrictions, DSA conflicts on iteration variables, `LINEAR` modifier/version cases, distribute-linear iterator filtering, `SCAN`/`INS CAN` reductions, and permutation parameter validation.
