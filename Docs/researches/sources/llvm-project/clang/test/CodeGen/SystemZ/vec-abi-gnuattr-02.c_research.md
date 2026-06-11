# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-02.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-02.c`
- Purpose: negative control showing `-fzvector` alone does not emit the visible vector ABI flag.
- Important symbols/config: external `bar(int)` and scalar local `Var`; `CHECK-NOT` asserts absence of the module flag.
- Dependencies/integration: guards against over-eager flag emission when vector types are unused in externally relevant ways.
- Risks/study notes: baseline suppression test; if flag insertion becomes purely option-driven, this fails.
