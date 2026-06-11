# Research: sources/llvm-project/clang/test/CodeGen/attr-personality.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-personality.c`
Purpose: positive and neutral tests for custom exception personalities, plus non-effect checks for invalid-but-callable ordinary functions used as personality operands. Key symbols are `function_with_custom_personality`, `function_without_custom_personality`, `cleanup_int`, and the `__invalid_personality_*` family. Integration role is IR personality selection under exception-enabled codegen; study note is that only actual EH-relevant functions get personality clauses in IR.
