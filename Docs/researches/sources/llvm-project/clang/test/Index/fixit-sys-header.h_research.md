# Research: sources/llvm-project/clang/test/Index/fixit-sys-header.h

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/fixit-sys-header.h`
Purpose: system-header fixture marked with `#pragma clang system_header` containing a function with an argument type mismatch candidate. Its integration role is to suppress user-facing fix-its in downstream diagnostics when the candidate declaration comes from system headers.
