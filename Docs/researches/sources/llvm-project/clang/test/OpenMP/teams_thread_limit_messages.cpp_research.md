# Research: sources/llvm-project/clang/test/OpenMP/teams_thread_limit_messages.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_thread_limit_messages.cpp`
- Purpose: diagnostic coverage for `thread_limit(...)` on `teams`, parallel to the `num_teams` tests but for per-team thread-count validation.
- Important symbols/config: template `tmain<T,C>`, scalar/non-scalar expressions, duplicate `thread_limit` clauses, positivity checks, and template-instantiation note at the `main` callsite.
- Dependencies/integration: parser/Sema-only coverage for teams clause validation under `target`+`teams`; ensures integral-expression requirements and duplicate-clause rejection.
- Risks/study notes: simpler than `num_teams`; main regression points are dependent-name misuse (`T` as type, not value), non-integral ternaries from `char*`, and parser recovery around missing parentheses.
