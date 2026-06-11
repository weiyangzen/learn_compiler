# Research: sources/llvm-project/clang/test/Index/create-libclang-parsing-reproducer.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/create-libclang-parsing-reproducer.c`
Purpose: parse-side analog of the reproducer emission test, including a remapped-file variant. Integration: `#pragma clang __debug parser_crash` forces failure, and the important contract is metadata tagging the operation as `parse` plus proper cleanup of the emission directory.
