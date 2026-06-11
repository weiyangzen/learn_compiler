# Research: sources/llvm-project/clang/test/CodeGen/AArch64/branch-protection-attr.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/branch-protection-attr.c`
Purpose: tests how per-function `target("branch-protection=...")` attributes map onto LLVM function attributes.
Important symbols/configuration: empty functions `none`, `std`, `btionly`, `paconly`, `leaf`, `bkey`, `pauthlr`, `gcs`, etc. RUN lines intentionally combine many command-line branch-protection flags so the source attribute must still produce the checked per-function IR attrs.
Dependencies/integration role: validates emission of attributes such as `"branch-target-enforcement"`, `"guarded-control-stack"`, `"sign-return-address"`, `"sign-return-address-key"`, and `"branch-protection-pauth-lr"`.
Risks/study notes: this is attribute-mapping coverage, not behavioral codegen coverage. The file is a good reference for accepted branch-protection spellings and how composite forms like `pac-ret+pc+bti` decompose in LLVM IR.
