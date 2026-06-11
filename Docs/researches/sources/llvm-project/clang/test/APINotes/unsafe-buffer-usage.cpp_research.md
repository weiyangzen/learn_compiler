# Research: sources/llvm-project/clang/test/APINotes/unsafe-buffer-usage.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/unsafe-buffer-usage.cpp`
- Purpose: validates APINotes integration with `[[clang::unsafe_buffer_usage]]` and warning behavior in C++17/C++20.
- Important symbols/config: dual-mode `RUN`s; AST dumps verify attribute presence/absence; executable code checks warning propagation to callers and suppression when functions are annotated.
- Dependencies/integration: includes `UnsafeBufferUsage.h`.
- Risks/study notes: important precedence rule: if source already has the attribute, APINotes should not duplicate or negate it.
