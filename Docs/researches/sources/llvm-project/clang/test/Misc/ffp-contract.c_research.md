# Research: sources/llvm-project/clang/test/Misc/ffp-contract.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/ffp-contract.c`
- Purpose/integration: codegen test on AArch64 that `-ffp-contract=fast -O3` enables fusion into `fmadd`.
- Risks/study notes: ABI/codegen relevant and target-specific; exact instruction selection is the contract here.
