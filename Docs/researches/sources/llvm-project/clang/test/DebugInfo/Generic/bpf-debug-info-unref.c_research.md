# Research: sources/llvm-project/clang/test/DebugInfo/Generic/bpf-debug-info-unref.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/bpf-debug-info-unref.c`
Purpose: ensures unreferenced BPF declarations do not produce debug entries. Key symbols are `unref`, `unref2`, `unused`, and `unused2`, with negative checks for `!DISubprogram` and `!DIGlobalVariable`. Integration is debug-info emission pruning for the BPF target; risk is mainly policy changes around declaration retention.
