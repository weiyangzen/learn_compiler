# Research: sources/llvm-project/clang/test/Sema/scope-check.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/scope-check.c`
Large control-flow legality suite for jumping across VLAs, cleanup variables, typedef’d VLAs, statement expressions, switch cases, indirect gotos, blocks, and `asm goto`. It validates “cannot jump … bypasses initialization” diagnostics and possible-target notes. This is a central semantic scope/CFG correctness file; fragile areas are label reachability and extension-specific control flow.
