# Research: sources/llvm-project/clang/test/Index/fixit-user-header.h

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/fixit-user-header.h`
Purpose: user-header counterpart to `fixit-sys-header.h`, providing the same function signature without `system_header` suppression. It exists solely so downstream tests can prove fix-its are emitted for user code but not for system-header declarations.
