# Research: sources/llvm-project/clang/test/Frontend/plugin-attribute-pp.cpp

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/plugin-attribute-pp.cpp`
Purpose: preprocessor-facing test for a plugin-defined attribute. It verifies `__has_attribute`, `__has_cpp_attribute`, and `__has_c_attribute` reflect the plugin-provided `example` attribute and stay false for unknown names.
