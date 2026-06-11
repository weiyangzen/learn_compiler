# Research: sources/llvm-project/clang/test/CodeGen/stack-protector-guard.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-protector-guard.c`
Purpose: checks stack protector guard configuration becomes LLVM module flags across multiple targets. `bar` uses a VLA to exercise the relevant code path, while RUN lines vary `-mstack-protector-guard`, `-reg`, `-offset`, and `-value-width`; AArch64 sysreg names and TLS register names for RISC-V/PPC are explicitly covered. Risk is target-specific option parsing drifting from emitted metadata names/values.
