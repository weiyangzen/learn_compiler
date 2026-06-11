# Research: sources/llvm-project/clang/test/DebugInfo/CXX/block-invocation-linkage-name.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/block-invocation-linkage-name.cpp`
Purpose: verifies linkage naming for block invoke functions in Itanium ABI debug info. Key symbols are block-taking `g`, `f`, nested block bodies, and the expected `___Z1f..._block_invoke` `DISubprogram`. Integration is Block/closure lowering plus DI name mangling.
