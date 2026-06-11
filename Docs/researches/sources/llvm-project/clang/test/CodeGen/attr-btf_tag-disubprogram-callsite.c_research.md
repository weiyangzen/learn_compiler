# Research: sources/llvm-project/clang/test/CodeGen/attr-btf_tag-disubprogram-callsite.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-btf_tag-disubprogram-callsite.c`
Purpose: ensures function declaration tags appear on `DISubprogram` metadata even when only used via a callsite in optimized IR. Important symbols are tagged extern `foo` and caller `foo2`. Integration role is debug metadata retention through optimization-oriented emission; risk is call-only declarations losing their BTF annotations.
