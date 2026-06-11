# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA510.td

Source group: `group-006410-49506a3e3082`
Grouped report: `Docs/researches/groups/group-006410-49506a3e3082_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA510.td`
Defines the Cortex-A510 scheduler model, still in-order (`MicroOpBufferSize = 0`) but much wider than A320 (`IssueWidth = 3`, `LoadLatency = 3`, `PostRAScheduler = 1`, `CompleteModel = 0`). It introduces finer resource partitioning: grouped integer ALUs (`CortexA510UnitALU0`, `ALU12`, `CortexA510UnitALU`), split load resources (`LdSt`, `Ld1`, grouped as `CortexA510UnitLd`), split vector ALUs (`VALU0`, `VALU1`, grouped as `CortexA510UnitVALU`), dual VMAC capacity, plus PAC and branch pipes.

Key symbols mirror A320 but are A510-specific: `CortexA510Write`, `CortexA510MCWrite`, `CortexA510MC_RC0Write`, BF16 mixed writes (`A510Write_10cyc_1VMAC_1VALU`, `...15cyc...`), PAC branch write (`A510Write_PAC_B`), and many `InstRW` overrides that pin some operations to narrower resources like `VALU0` or `ALU0`. Dependencies are the same LLVM scheduling primitives and AArch64 opcode namespace; this file’s role is to describe A510-specific dispatch/resource contention for scalar, ASIMD, crypto, PAC, BF16, and large SVE subsets. Risks are similar: regex-heavy instruction classification, `CompleteModel = 0`, disabled overlap checks, and some potentially non-obvious modeling choices such as `IssueWidth = 3` alongside comments describing “dual-issues under most circumstances.” Study notes: the most useful comparison is against A320, because the file preserves the same coverage shape while changing pipe topology and throughput assumptions.
