# Research: sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFCallLowering.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/GISel/BPFCallLowering.cpp`
Purpose: minimal GlobalISel call-lowering stub for BPF. Important symbols: `lowerReturn` emits `BPF::RET` only for no-value returns, `lowerFormalArguments` succeeds only with no vregs, and `lowerCall` always fails. Integration role: advertises that BPF GlobalISel support exists but is largely unimplemented. Risk/study: any nontrivial call/arg/return path must fall back elsewhere or remain unsupported.
