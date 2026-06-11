# Research: sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBanks.td

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFRegisterBanks.td`
Purpose: declarative GlobalISel bank description for BPF. Important configuration: a single `GPRRegBank` over register class `GPR`. Integration role: indicates BPF currently models one general-purpose bank, matching the backend’s simplicity. Risk/study: no bank partitioning means fewer selection distinctions but also fewer opportunities for richer lowering.
