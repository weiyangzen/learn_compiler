# Research: sources/llvm-project/clang/test/DebugInfo/BPF/builtin-preserve-access-index-nonptr.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtin-preserve-access-index-nonptr.c`
Purpose: checks debug metadata attached to `llvm.preserve.*.access.index` intrinsics for non-pointer access chains like `arg->b[2]`. Key symbols are macro `_`, struct `s1`, and metadata nodes `!llvm.preserve.access.index`. Study note: this is about preserving structural access provenance for BPF CO-RE style consumers.
