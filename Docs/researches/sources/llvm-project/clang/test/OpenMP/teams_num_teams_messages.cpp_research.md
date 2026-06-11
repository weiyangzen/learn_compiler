# Research: sources/llvm-project/clang/test/OpenMP/teams_num_teams_messages.cpp

Source group: `group-006016-eea58376ccb3`
Grouped report: `Docs/researches/groups/group-006016-eea58376ccb3_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_num_teams_messages.cpp`
- Purpose: diagnostic test for `num_teams(...)` clause parsing and validation on `teams` and combined target/teams/distribute forms.
- Important symbols/config: template `tmain<T, C>`, `test_invalid_syntax`, delimiter-mismatch helpers, and `test_template_type_constants<Lower, Upper>`; covers scalar expression checks, duplicate clauses, positivity, 2-argument lower/upper-bound form, and template instantiation notes.
- Dependencies/integration: exercises parser recovery and semantic validation shared across standalone `teams` and combined directives such as `target teams distribute parallel for simd`.
- Risks/study notes: bound-pair syntax (`lower:upper`) and mismatched delimiters are easy parser-regression points; template-instantiated diagnostics matter because they verify delayed checking on dependent constants.
