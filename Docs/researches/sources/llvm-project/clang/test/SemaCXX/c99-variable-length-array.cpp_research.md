# Research: sources/llvm-project/clang/test/SemaCXX/c99-variable-length-array.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/c99-variable-length-array.cpp`
Purpose: broader C++ VLA extension coverage, including templates and invalid uses of variably modified types. Important symbols: `vla`, `vla_in_template`, `X0`, `X1`, `accept_array`, `local_classes`, and many PR namespaces. Dependencies/config: VLA-extension warnings, with and without the new constant interpreter. Integration role: ensures VLAs warn in templates, cannot appear in template args, non-type template params, local classes, or `new` of typedef’d VLA types, and interact correctly with deduction. Risks/study notes: combines extension warnings with template-instantiation diagnostics, so note locations are important.
