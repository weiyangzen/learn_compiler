# Research: sources/llvm-project/clang/test/AST/ast-dump-bpf-attr.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-bpf-attr.c`
Purpose: tiny regression test ensuring BPF `btf_type_tag` survives in the printed type. The only symbol is `g`, declared as `int __attribute__((btf_type_tag("rcu"))) *`; integration is type attribute printing on the BPF target. Risk is low but tightly tied to exact pretty-print spelling.
