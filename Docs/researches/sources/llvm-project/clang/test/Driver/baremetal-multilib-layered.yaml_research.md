# Research: sources/llvm-project/clang/test/Driver/baremetal-multilib-layered.yaml

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-layered.yaml`
- Purpose: demonstrates layered multilib selection, not single-best selection.
- Key coverage: `softfp` maps to `soft`, so both `softfp` and `soft` include/lib roots appear. `-print-multi-directory` prints both.
- Dependencies/integration: `Variants` for `-mfloat-abi=soft` and `softfp`, plus a `Mappings` rule.
- Risks/study notes: useful study case for “more than one multilib can match”; this is different from the last-wins model in simpler configs.
