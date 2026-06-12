# Research: sources/llvm-project/flang/lib/Semantics/check-coarray.h

## Purpose

Declares semantic visitor hooks for Fortran coarray and image-control constructs. The checker covers synchronization statements, teams, events, locks, critical/change-team bodies, image selectors, and distinctness of coarray association names.

## Important APIs/data structures

- `CoarrayChecker` derives virtually from `BaseChecker`.
- Public `Leave(...)` hooks handle `ChangeTeamStmt`, `EndChangeTeamStmt`, `SyncAllStmt`, `SyncImagesStmt`, `SyncMemoryStmt`, `SyncTeamStmt`, `NotifyWaitStmt`, `EventPostStmt`, `EventWaitStmt`, `LockStmt`, `UnlockStmt`, `CriticalStmt`, `ImageSelector`, and `FormTeamStmt`.
- Public `Enter(...)` hooks handle `CriticalConstruct` and `ChangeTeamConstruct` body restrictions.
- Private helpers `CheckNamesAreDistinct(...)` and `Say2(...)` support `CHANGE TEAM` association diagnostics.

## Control flow

The visitor framework calls `Leave` after expression analysis has populated statements and calls `Enter` when construct-level body checks need to walk nested blocks. The header does not implement behavior but exposes the complete parse-node surface for coarray semantic validation.

## Dependencies

The header includes `flang/Semantics/semantics.h` for checker infrastructure and `<list>` for coarray association lists. It depends on parser node declarations provided transitively by semantic infrastructure.

## Integration points

`CoarrayChecker` is part of Flang's semantic pass and interacts with expression analysis, definability checking, parser tree walking, and source-located diagnostics in its implementation.

## Risks

Because many `Leave` hooks validate similar `STAT`/`ERRMSG` and coindexed-object rules, adding a new coarray statement requires matching the visitor hook shape exactly. Missing a hook leaves a Fortran constraint unenforced.

## Test/build signals

Build signals are linkage with `check-coarray.cpp` and availability of all parser node types. Behavioral tests should cover synchronization lists, repeated specifiers, coindexed `STAT`/`ERRMSG`, event and lock type checks, image-selector stat variables, and invalid transfers into or out of `CRITICAL` and `CHANGE TEAM` constructs.
