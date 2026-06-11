# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-2.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-2.c`
- Purpose: checks that `-mbackchain` sets a `"backchain"` function attribute in emitted IR.
- Important symbols: trivial `foo`.
- Configuration: driver invocation through `%clang`, target `s390x-linux`, emits LLVM IR.
- Dependencies: SystemZ target attribute plumbing rather than language/library features.
- Integration role: guards command-line option propagation from driver/cc1 into IR attributes.
- Risks: attribute spelling is hard-coded.
- Study notes: pair with `mbackchain.c` and `mbackchain-3.c` for cc1 vs driver and positive vs negative coverage.
