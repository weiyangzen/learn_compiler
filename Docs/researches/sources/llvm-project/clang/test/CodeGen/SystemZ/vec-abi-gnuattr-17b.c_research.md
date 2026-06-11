# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-17b.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-17b.c`
- Purpose: positive test that a global function pointer using a narrow vector argument exposes the ABI.
- Important symbols/config: `void (*bar)(v2i32 Arg);`.
- Dependencies/integration: combines global-object exposure with narrow-vector and function-pointer typing.
- Risks/study notes: another guard against width-specific omissions.
