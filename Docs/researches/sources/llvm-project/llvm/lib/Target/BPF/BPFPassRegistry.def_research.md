# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFPassRegistry.def

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFPassRegistry.def`
Registers BPF-specific pass names for the new pass manager pass-builder integration. It exposes simple function passes (`bpf-aspace-simplify`, `bpf-ir-peephole`) and a parameterized pass (`bpf-preserve-static-offset` with `allow-partial`). This file is not algorithmic, but it is the user-facing pipeline contract for textual pass pipelines. If a pass name or option parser changes, this registry must stay in sync.
