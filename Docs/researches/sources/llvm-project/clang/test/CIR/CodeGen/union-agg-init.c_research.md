# Research: sources/llvm-project/clang/test/CIR/CodeGen/union-agg-init.c

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/union-agg-init.c`
Purpose: validates aggregate initialization and return of unions/records containing unions in C mode, including zero-padding behavior.

Important symbols/configuration: `vec3`, `needs_padding`, `outer`, `ret_vec3`, `ret_outer`. CIR checks field-by-field stores for designated union init and a full constant-record store for padded `struct outer`; OGCG references a materialized constant `@__const.ret_outer.o`.

Dependencies/integration: compares CIR aggregate construction against LLVM memory form (`alloca`, `getelementptr`, constant stores or `memcpy`). The main semantic point is that C mode zero-fills padding in the tested initializer form.

Risks/study notes: the C vs C++ padding difference is the reason this file exists. `ret_outer` is especially useful for ABI/layout study because it shows CIR emitting a structured constant including explicit trailing padding bytes, while OGCG prefers a constant global plus `memcpy`.
