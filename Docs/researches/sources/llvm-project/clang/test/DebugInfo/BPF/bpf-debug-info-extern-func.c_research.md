# Research: sources/llvm-project/clang/test/DebugInfo/BPF/bpf-debug-info-extern-func.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/bpf-debug-info-extern-func.c`
Purpose: ensures debug info is emitted for extern functions referenced only via global initializer addresses, because BPF/BTF linkers expect every symbol to have type info. Key symbols are `extern void fn(void);` and `void (*pfn)(void)=&fn;`. Integration role: symbol reachability into debug emission.
