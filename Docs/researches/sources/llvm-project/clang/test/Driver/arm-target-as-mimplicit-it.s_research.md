# Research: sources/llvm-project/clang/test/Driver/arm-target-as-mimplicit-it.s

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-target-as-mimplicit-it.s`
Purpose: equivalent precedence/forwarding test for assembler-side `-mimplicit-it`, via both `-Wa,` and `-Xassembler`, including last-one-wins and invalid value handling. Study note: it also checks the consumed argument is not spuriously warned as unused.
