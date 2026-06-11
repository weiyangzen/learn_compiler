# Research: sources/llvm-project/clang/test/SemaCXX/friend-template-redecl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend-template-redecl.cpp`
Purpose: checks friend function template redeclaration/definition matching, `noexcept` retention, and invalid qualified friend declarations. Symbols/config: `HasFriend`, `foo`, `bar`, and `droid`; one friend template matches `::droid`, another mismatched non-type template friend is rejected. Dependencies/integration: semantic regression for friend injection and later call lookup through both direct call and template `bar`. Risks/study: note the `FIXME` about missing explanatory note on the bad `droid` candidate.
