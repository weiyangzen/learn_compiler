# Research: sources/llvm-project/flang/lib/Parser/executable-parsers.cpp

## Purpose
This file defines parsers for executable constructs and action statements: execution parts, block bodies, control constructs, coarray synchronization statements, and CUDA Fortran kernel DO constructs.

## Important APIs/data structures
- `executableConstruct`, `executionPartConstruct`, `ExecutionPart`, and `ActionStmt` are the central executable grammar aggregators.
- Construct parsers include `AssociateConstruct`, `BlockConstruct`, `ChangeTeamConstruct`, `CriticalConstruct`, `DoConstruct`, `IfConstruct`, `CaseConstruct`, `SelectRankConstruct`, and `SelectTypeConstruct`.
- Statement parsers include `CycleStmt`, `ExitStmt`, `GotoStmt`, `ComputedGotoStmt`, `StopStmt`, `NotifyWaitStmt`, sync/event/team/lock statements, and CUF kernel launch structures.
- Loop-related parsers include `ConcurrentHeader`, `ConcurrentControl`, `LocalitySpec`, `LoopControl`, `LabelDoStmt`, `NonLabelDoStmt`, and `EndDoStmt`.

## Control flow
Execution-part parsing repeatedly parses `executionPartConstruct` until input no longer matches. `executableConstruct` tries special captured label-DO handling first, then DO constructs and action statements before other block constructs. Structured constructs parse their opening statement with `statement(...)`, a `block`, optional repeated branch blocks, and a required matching end statement. DO parsing uses `EnterNonlabelDoConstruct` and `LeaveDoConstruct` hooks to maintain construct state.

## Dependencies
- Uses the core combinators and shared grammar from `basic-parsers.h`, `expr-parsers.h`, `misc-parsers.h`, `stmt-parser.h`, `token-parsers.h`, and `type-parser-implementation.h`.
- Depends on declaration and expression parsers for type specs, selectors, scalar expressions, assignments, and variables.
- Integrates OpenMP/OpenACC and compiler directive parsers through indirect alternatives.

## Integration points
- Supplies `block` consumers through `misc-parsers.h`, enabling nested executable bodies across Fortran, OpenACC, and other directive constructs.
- `ExecutionPartConstruct` accepts FORMAT, ENTRY, DATA, and extension NAMELIST statements in execution regions.
- Error recovery detects misplaced declarations in the execution part and obsolete legacy extension statements.
- CUF kernel constructs combine directive syntax with optional nested `DoConstruct`.

## Risks
- Action statement ordering matters: assignment and pointer assignment are ambiguous with several statement forms, and DO is attempted early for better diagnostics.
- Label DO handling is stateful and interacts with END DO recognition for old-style loops.
- Many constraints are intentionally deferred to semantic analysis, especially construct-name matching and coarray synchronization validity.
- Recovery alternatives can suppress cascaded errors, but overly broad recovery may accept malformed input too far.

## Test/build signals
- Tests should cover nested DO/IF/SELECT/BLOCK constructs, label DO ending with END DO, execution-part misplaced declarations, action statement ambiguity, and named construct recovery.
- Coarray statement tests should exercise sync-stat lists and optional parenthesized forms.
- CUDA feature tests should cover `!$CUF KERNEL DO` launch configurations and reductions under feature gating.
