# Research: sources/llvm-project/clang/test/Driver/arm-execute-only.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-execute-only.c`
Purpose: validates `-mexecute-only`/`-mpure-code` acceptance, incompatibilities, and diagnostics across ARM sub-architectures and assembler mode. Key interactions are with `-mno-movt`, `-fropi`, `-frwpi`, PIC/PIE flags, and Thumb v6-M; risks/study: this is a policy test for mutually exclusive code-model/security flags, so changes in diagnostic wording or supported sub-arch list will ripple here.
