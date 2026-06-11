# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_misc_messages.c

Source group: `group-005947-dbdee36c466d`
Grouped report: `Docs/researches/groups/group-005947-dbdee36c466d_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_misc_messages.c`
- Purpose: C-mode diagnostics for general `target teams distribute` behavior, complementing the C++ tests with parser recovery, clause syntax, and basic semantic checks.
- Important symbols/config: covers top-level invalid directives, non-loop statements, protected-scope branches, extra-token recovery, malformed `collapse/private/lastprivate/firstprivate`, and a small loop-type check in `test_loop_messages()`.
- Dependencies/integration: validates C frontend handling of the directive and clause parser without C++-specific constructors/access control; still depends on OpenMP loop canonicalization and data-sharing conflict checks.
- Risks/study notes: overlaps with C++ coverage but is valuable because C diagnostics often differ subtly in wording and accepted loop-variable categories; watch the pointer-vs-integer wording difference in the final loop tests.
