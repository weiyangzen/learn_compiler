# Research: sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-alloc_align-on-function-variable.cpp

Source group: `group-005759-8884ab781fad`
Grouped report: `Docs/researches/groups/group-005759-8884ab781fad_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-alignment-assumption-attribute-alloc_align-on-function-variable.cpp`
Purpose: tests `alloc_align(2)` on a function declaration when the alignment value is runtime-variable, and verifies caller-side assumption checking. Important symbols/configuration: `passthrough(char **x, unsigned long alignment)` with `alloc_align(2)` and `caller(x, alignment)`. Dependencies/integration: alloc_align affects the caller’s knowledge of the return pointer, not the callee body; sanitizer modes insert dynamic mask checks before `llvm.assume`. Risks/study notes: the returned pointer itself is unchecked inside `passthrough`; all semantics are expressed at use sites.
