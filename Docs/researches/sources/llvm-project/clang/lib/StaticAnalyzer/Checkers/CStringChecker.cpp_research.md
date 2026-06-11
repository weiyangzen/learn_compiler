# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CStringChecker.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CStringChecker.cpp`
- Purpose: path-sensitive modeling and bug reporting for C/POSIX string/memory APIs plus a small amount of C++ `std::copy` handling. It is both a modeling backend (`registerCStringModeling`) and a family of frontends (`NullArg`, `OutOfBounds`, `BufferOverlap`, `NotNullTerm`, `UninitializedRead`).
- Important symbols/config: `CStringChecker` implements `eval::Call`, statement/symbol/region callbacks, and a `CallDescriptionMap<FnCheck>` dispatch table for libc/string APIs. `REGISTER_MAP_WITH_PROGRAMSTATE(CStringLength, const MemRegion *, SVal)` stores inferred string lengths across the symbolic state.
- Dependencies: deep integration with analyzer core abstractions: `ProgramStateRef`, `SVal`, `MemRegion`, `DynamicExtent`, invalidation traits, bug reporter visitors, and `CallDescription`. It also relies on `InterCheckerAPI.h` and `BugReporterVisitors.h` for cross-checker/state reporting behavior.
- Integration role: models return values, null/bounds/overlap preconditions, source/destination invalidation, and post-call string-length facts. Other checkers can depend on this modeling even with reporting frontends disabled.
- Risks: several comments explicitly note precision/consistency gaps. Proven OOB/overlap sometimes returns the original state when the frontend is disabled, so analysis may continue along UB paths. String-length tracking ignores some region kinds, embedded NULs, many partial writes, and falls back to unknown/invalidation often. `memset` modeling is intentionally narrow.
- Study notes: the core reusable helpers are `checkNonNull`, `CheckLocation`, `CheckBufferAccess`, `CheckOverlap`, `getCStringLength`, and the invalidation helpers. `evalStrcpyCommon` is the densest function: it unifies `strcpy`/`strncpy`/`stpcpy`/`strlcpy`/`strcat`/`strncat`/`strlcat` behavior, overflow checks, return modeling, and final length propagation.
