# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StdLibraryFunctionsChecker.cpp

Source group: `group-004997-c47f0627832e`
Grouped report: `Docs/researches/groups/group-004997-c47f0627832e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StdLibraryFunctionsChecker.cpp`
- Purpose: path-sensitive modeling of standard-library calls using declarative summaries instead of body farms, with explicit branch control for return values, argument validity, and `errno` effects.
- Core model:
  - `Summary` = invalidation mode (`NoEvalCall` vs `EvalCallAsPure`) + per-call `SummaryCase`s + unconditional argument constraints.
  - `SummaryCase` = constraint set + `ErrnoConstraintBase` policy + optional note.
  - `ValueConstraint` hierarchy models preconditions/branch conditions:
    - `RangeConstraint` for integral intervals.
    - `ComparisonConstraint` for relations between arguments/return.
    - `NullnessConstraint` / `BufferNullnessConstraint` for pointer validity.
    - `BufferSizeConstraint` for dynamic extent vs required size.
  - `Signature` matches `FunctionDecl`s by canonical types, with `Irrelevant` placeholders and special handling for `restrict` in non-C99 modes.
- Important hooks and behavior:
  - `checkPreCall` enforces argument constraints, emits `BT_InvalidArg` reports, and adds assumption notes.
  - `checkPostCall` applies branch cases, splits states, and attaches case/`errno` notes.
  - `evalCall` conjures return symbols for “pure” modeled functions to avoid normal invalidation.
  - `initFunctionSummaries` lazily builds `FunctionSummaryMap` from AST/preprocessor-discovered types/macros and many hardcoded summaries.
- Configuration/state:
  - `DisplayLoadedSummaries`, `ModelPOSIX`, `ShouldAssumeControlledEnvironment`, `AddTestFunctions`.
  - Registration exposes main checker and a tester variant that injects synthetic `__test_*` summaries.
- Visible dependencies:
  - `ErrnoModeling.h` for `errno` state transitions.
  - Static Analyzer core (`CallEvent`, `CheckerContext`, `DynamicExtent`, constraint manager, bug reporting).
  - AST/preprocessor lookup for types like `FILE`, `socklen_t`, macro values like `EOF` and `AT_FDCWD`.
- Integration role:
  - Central library-modeling table for C/POSIX APIs (`ctype`, I/O, files, sockets, pthreads, time, env, etc.).
  - Bridges precondition checking, return-value constraints, and `errno` protocol so other analyzers can reason from summarized call effects.
- Risks and limits visible in code:
  - Large manual summary table is precision-sensitive and easy to drift from real libc/POSIX behavior.
  - Several `FIXME`s acknowledge incomplete modeling (POSIX separation, `mmap` errno, `PATH_MAX`, `SEEK_*`, locale-specific behavior).
  - Some behavior is intentionally unsound to suppress noise, e.g. `fileno` modeled as effectively non-failing.
  - Multiple paths call `llvm_unreachable` on supposedly impossible states or unsupported descriptions, so malformed summaries/helpers can hard-fail.
  - Fallback signatures using `Irrelevant` improve coverage but reduce type-specific validation.
- Study notes:
  - Read the file as a mini DSL implementation first, then the summary population table.
  - `Ret` is a sentinel arg number for return-value constraints.
  - `RangeConstraint::apply` works by excluding complementary ranges, not directly intersecting allowed ranges.
  - Test-only summaries near the end are useful examples of every constraint flavor.
