# Research: sources/llvm-project/clang/test/CodeGen/ms-volatile.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-volatile.c`
Purpose: validates `-fms-volatile` semantics. Small aligned volatile copies (`int`, `float`, structs containing them) become acquire/release atomics, while larger or oddly aligned cases (`double`, `long long`, packed field `qux.f`) stay plain volatile loads/stores. Integration role is Microsoft volatile-mode IR generation; risk is overusing atomics or generating invalid atomic accesses on packed data.
