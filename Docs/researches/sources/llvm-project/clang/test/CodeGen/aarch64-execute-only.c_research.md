# Research: sources/llvm-project/clang/test/CodeGen/aarch64-execute-only.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aarch64-execute-only.c`
- Purpose: driver test for AArch64 execute-only codegen feature selection.
- Important symbols/config: RUN lines use `-###` to inspect driver output for `-mexecute-only`, `-mno-execute-only`, and GCC-compatible aliases `-mpure-code` / `-mno-pure-code`. Dummy function `a` exists only to make the TU compile.
- Dependencies/integration: checks driver-to-cc1 feature forwarding via FileCheck on emitted command-line text, specifically presence/absence of `"+execute-only"`.
- Risks: only validates option plumbing, not generated machine code or section permissions.
- Study notes: this is a last-flag-wins test and also documents `-mpure-code` as a compatibility spelling of execute-only.
