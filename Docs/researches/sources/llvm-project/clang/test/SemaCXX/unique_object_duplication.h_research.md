# Research: sources/llvm-project/clang/test/SemaCXX/unique_object_duplication.h

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unique_object_duplication.h`
- Purpose: comprehensive warning suite for `-Wunique-object-duplication`, focusing on objects that may be duplicated across DSOs because they are defined in headers with external linkage but hidden/non-exported visibility.
- Important symbols/config: visibility macros `HIDDEN` / `VISIBLE`; namespaces `StaticLocalTest`, `GlobalTest`, `TemplateTest`, `NestedClassTest`; many inline variables, inline functions with static locals, references/pointers, nested classes, and platform-specific expected diagnostics.
- Dependencies/integration: combines C++17 inline variables, visibility attributes / `__declspec(dllexport)`, local statics, lambda statics, templates, and linkage rules.
- Risks/study notes: the warning logic is intentionally conservative about mutability and dynamic initialization, but suppresses template noise and some pointer/new cases. It is ABI/deployment-oriented rather than pure language semantics.
