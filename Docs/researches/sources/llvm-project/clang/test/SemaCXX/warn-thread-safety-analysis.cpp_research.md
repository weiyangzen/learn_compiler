# Research: sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-analysis.cpp

Source group: `group-006083-3f9b7c14f102`
Grouped report: `Docs/researches/groups/group-006083-3f9b7c14f102_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-analysis.cpp`
Purpose: an exhaustive Clang `-verify` semantic test for C++ thread-safety analysis across C++11/C++20 and both `USE_CAPABILITY=0/1`. It exercises attribute parsing, CFG-based lock-state tracking, lock expression canonicalization, substitution/remapping, smart-pointer handling, scoped lockables, try-lock flow reasoning, alias tracking, existential pattern matching, reentrant capabilities, function pointers, lambdas, and many regression cases.

Important symbols/configuration:
- `RUN:` lines enable `-Wthread-safety`, `-Wthread-safety-pointer`, `-Wthread-safety-beta`, disable negative-capability diagnostics here, and require exceptions.
- Core test fixtures are `Mutex`, `MutexLock`, `ReaderMutexLock`, `ReleasableMutexLock`, `DoubleMutexLock`, template/variadic scoped locks, and the wildcard `*` lock helpers `beginNoWarnOnReads/Writes`.
- Helper types broaden expression coverage: `SmartPtr`, `MyString`, `MyMap`, `MyContainer`, plus many local `Foo`/`Bar`/`Cell` patterns.
- Diagnostics are encoded with `expected-warning`/`expected-note`; these are the ABI of the test.

Dependencies/integration role:
- Depends on `thread-safety-annotations.h` macros such as `GUARDED_BY`, `PT_GUARDED_BY`, `LOCK_RETURNED`, `EXCLUSIVE_LOCK_FUNCTION`, `ASSERT_*`, `LOCKS_EXCLUDED`, `REENTRANT_CAPABILITY`.
- Lives in `clang/test/SemaCXX`, so it validates Sema/analyzer behavior, not runtime locking.
- Acts as a regression net for many previously fragile areas: delayed attribute parsing, out-of-line definitions, templates, constructors/destructors, lambdas, function pointers, and alias analysis.

Risks:
- Very large monolithic file; small wording or path-sensitive analysis changes can break many expectations.
- Several `FIXME` comments document known false positives/false negatives and unsupported cases, so some behavior is intentionally imperfect.
- Test coverage is broad but manually curated; semantics depend heavily on exact diagnostic text and lock-expression pretty-printing.

Study notes:
- Read it as feature clusters, not linearly: basic guarded data, shared/exclusive mismatches, required/excluded locks, lock ordering, try-lock CFG reasoning, scoped/relockable locks, `LOCK_RETURNED`, smart pointers, negative/reentrant capabilities, alias tracking.
- Many namespaces are targeted regressions or ports from GCC thread-safety tests; they show which semantic corner cases mattered historically.
- The newer/interesting areas in this snapshot are alias tracking of capabilities, support for derived smart pointers, reentrancy-depth reasoning, scoped-lock parameter annotations, and function-pointer/lambda attributes.
