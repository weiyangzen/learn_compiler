# Research: sources/llvm-project/clang/test/Sema/callingconv-cast.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/callingconv-cast.c`
Purpose: warning and fix-it coverage for casts between incompatible calling conventions on Windows x86. Important symbols are `WINAPI`, `callback_t`, several mismatched function definitions/declarations, and use sites that should or should not warn. Dependencies/config: MSVC and GNU Windows ABIs, parseable fix-it output checks. Integration role: diagnostics UX for calling-convention mismatches, including source-fix suggestions. Study note: the test intentionally shows suppression paths like routing through `void *`, which clarifies the warning’s scope.
