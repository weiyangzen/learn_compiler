# Research: sources/llvm-project/flang/lib/Semantics/check-coarray.cpp

## Purpose

Implements semantic checks for coarray, team, event, lock, image-control, `CRITICAL`, and `CHANGE TEAM` constructs. It enforces Fortran constraints on synchronization specifiers, coindexed variables, ISO_FORTRAN_ENV event/lock/team/notify types, image sets, construct body restrictions, and association-name distinctness.

## Important APIs/data structures

- `CoarrayChecker` visitor methods are the public implementation surface declared in the header.
- `CriticalBodyEnforce` walks a critical construct body, records labels, and rejects `RETURN` and image-control statements.
- `ChangeTeamBodyEnforce` walks a change-team construct body, records labels, and rejects `RETURN`.
- `CheckTeamType`, `CheckSyncStatList`, `CheckSyncStat`, `CheckCoindexedStatOrErrmsg`, `CheckEventVariable`, `CheckEventWaitSpecList`, and `CheckLockVariable` are local helpers for recurring constraints.
- `LabelEnforce` is used after body walking to enforce label transfer restrictions for `CRITICAL` and `CHANGE TEAM`.

## Control flow

Statement `Leave` hooks perform local validation after expressions are available. Sync statements run repeated `STAT`/`ERRMSG` checks and reject coindexed stat or message variables. `SYNC IMAGES` additionally validates rank of integer image sets and folds constant image numbers to reject values below one. Team statements validate `TEAM_TYPE` and variable requirements. Event and notify statements validate derived types, coarray status, coindexed restrictions, and event-wait specifier repetition.

For construct-level checks, `Enter(CriticalConstruct)` and `Enter(ChangeTeamConstruct)` walk the body with an enforcement visitor, then walk again with `LabelEnforce` using collected labels. `CheckNamesAreDistinct` checks `CHANGE TEAM` coarray associations by inserting coarray and selector source names into a set and attaching prior-use diagnostics.

## Dependencies

The file depends on `definable.h`, evaluate expression/type utilities, parser parse-tree and walking utilities, parser message support, and semantic tools. It uses `GetExpr`, `NoteUsedSymbols`, `IsTeamType`, `IsEventType`, `IsNotifyType`, `IsLockType`, `ExtractCoarrayRef`, `WhyNotDefinable`, `IsImageControlStmt`, and `LabelEnforce`.

## Integration points

The checker integrates with expression analysis through `GetExpr`, with symbol-use tracking through `NoteUsedSymbols`, and with definability analysis for lock variables. It also depends on parser tree traversal to validate nested body restrictions that cannot be checked by a single statement hook.

## Risks

Repeated specifier checks rely on per-statement local booleans, so helper reuse must preserve the exact list name and diagnostic context. Constant image-set validation only diagnoses folded constants; nonconstant invalid values remain runtime concerns. Construct body walking must include end statements where labels can appear. Name distinctness uses `CharBlock` source identity, which is appropriate after name resolution but sensitive to parser/source lifetime assumptions.

## Test/build signals

Tests should cover duplicated `STAT`, `ERRMSG`, `UNTIL_COUNT`, and `ACQUIRED_LOCK`; coindexed stat/message variables; invalid `TEAM_TYPE`, `EVENT_TYPE`, `NOTIFY_TYPE`, and `LOCK_TYPE`; non-coarray notify variables; invalid image numbers; `RETURN` or image-control statements in `CRITICAL`; `RETURN` in `CHANGE TEAM`; illegal branch labels; and repeated coarray association names. Build signals require parser walking and semantic tools to compile cleanly.
