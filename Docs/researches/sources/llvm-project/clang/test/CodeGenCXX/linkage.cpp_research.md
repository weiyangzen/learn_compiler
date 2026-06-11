# Research: sources/llvm-project/clang/test/CodeGenCXX/linkage.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/linkage.cpp`
- Purpose: tests linkage of templates instantiated with local classes/enums/types from inline, static inline, non-inline, template, nested-member, and static-local contexts.
- Important symbols/config: namespaces `test1`..`test18`; repeated pattern of local type `S/T` feeding template `f` or `foo`.
- Dependencies/integration: Darwin x86_64, `-O1`; checks emitted functions are `linkonce_odr`, `internal`, or weak globals depending on containing linkage.
- Risks/study notes: valuable catalog of how enclosing scope linkage affects template artifacts involving local types.
