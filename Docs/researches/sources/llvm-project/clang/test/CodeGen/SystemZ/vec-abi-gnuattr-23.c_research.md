# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-23.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-23.c`
- Purpose: positive test for external vector variable use, also ensuring the module flag is emitted only once.
- Important symbols/config: `extern v4i32 Var;`, static helpers `foo` and `bar` each update `Var`, exported `fun1`/`fun2`.
- Dependencies/integration: checks deduplicated module-flag insertion under multiple exposure sites.
- Risks/study notes: the “only once” requirement matters because duplicate module flags are an IR error.
