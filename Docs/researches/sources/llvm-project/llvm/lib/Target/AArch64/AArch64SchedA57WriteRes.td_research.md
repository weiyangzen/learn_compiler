# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA57WriteRes.td

Source group: `group-006410-49506a3e3082`
Grouped report: `Docs/researches/groups/group-006410-49506a3e3082_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedA57WriteRes.td`
This is a support file that defines the reusable `SchedWriteRes` building blocks for the Cortex-A57 model. It does not map instructions itself; instead it provides a large naming scheme (`A57Write_<latency>cyc_<resource counts>[_Forward]`) covering 1- through 13-micro-op combinations across A57 pipeline types (`B`, `I`, `M`, `L`, `S`, `X`, `W`, `V`), with `NumMicroOps`, `Latency`, and long-latency `ReleaseAtCycles` where needed.

Important symbols are the entire `A57Write_*` family, especially the `_Forward` variants such as `A57Write_5cyc_1V_FP_Forward`, `A57Write_5cyc_1W_Mul_Forward`, and `A57Write_4cyc_1X_NonMul_Forward`, which are referenced from `SchedReadAdvance` rules in the main A57 schedule file. Dependencies are implicit: this file assumes `A57Unit*` resources already exist in the including scope. Its integration role is to centralize the combinatorial resource/latency vocabulary so `AArch64SchedA57.td` can focus on instruction classification. Risks are mostly maintenance and consistency: the naming convention is dense, manual, and easy to misuse, and correctness depends on consumers selecting the exact intended write-res variant. Study notes: learn to parse names like `A57Write_6cyc_1I_6S_4V`; once the convention is clear, the A57 main schedule becomes much easier to follow.
