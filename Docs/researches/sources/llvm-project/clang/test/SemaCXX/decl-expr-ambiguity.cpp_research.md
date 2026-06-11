# Research: sources/llvm-project/clang/test/SemaCXX/decl-expr-ambiguity.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decl-expr-ambiguity.cpp`
- Purpose: another parser ambiguity file covering declaration vs expression disambiguation in statements and declarators.
- Important symbols: cast-looking expressions `T(a)->m`, vexing parse declarations `int fd(T(a));`, function/object confusions with `RAII`, hidden-type-name diagnostics in `PR11874`, and temporary-from-function-call patterns.
- Dependencies/configuration: `-pedantic-errors`, multiple GNU C++ and Objective-C++ modes.
- Integration role: protects parsing and diagnostic recovery in ambiguous declaration/expression contexts, including GNU extensions like `typeof`.
- Risks/study notes: this is warning-heavy and relies on precise parse choice; many cases intentionally produce both a warning and downstream semantic fallout.
