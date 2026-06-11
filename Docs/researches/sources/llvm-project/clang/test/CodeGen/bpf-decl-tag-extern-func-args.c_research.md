# Research: sources/llvm-project/clang/test/CodeGen/bpf-decl-tag-extern-func-args.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-decl-tag-extern-func-args.c`
Purpose: checks BTF declaration tags on extern function parameters are emitted into debug metadata. `foo`, `bar`, and `buz` use `__attribute__((btf_decl_tag(...)))`, and FileCheck matches `!DILocalVariable` annotations and retainedNodes on each extern `DISubprogram`. Integration role: protects BPF debug-info fidelity for annotated function arguments even without definitions. Risk/study note: unnamed parameter tagging (`buz`) is included.
