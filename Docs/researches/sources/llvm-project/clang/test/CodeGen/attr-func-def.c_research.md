# Research: sources/llvm-project/clang/test/CodeGen/attr-func-def.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-func-def.c`
Purpose: checks that definition-time attributes override or coexist correctly under optimization, specifically `__attribute__((optnone))` on `foo1` while the TU is compiled with `-Oz`. `foo2` should keep `optsize`, while `foo1` gets `optnone`; that split is the core configuration. Integration role is a regression guard around function-definition attribute propagation; risk is any change in the rule ordering between `-Oz` defaults and explicit `optnone`.
