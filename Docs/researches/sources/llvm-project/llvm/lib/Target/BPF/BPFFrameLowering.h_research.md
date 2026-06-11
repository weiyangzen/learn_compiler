# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFFrameLowering.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFFrameLowering.h`
Purpose: declares the BPF frame-lowering class.
Important symbols/configuration: stack grows down, alignment 8, local area offset 0; `eliminateCallFramePseudoInstr()` erases pseudos.
Dependencies: `TargetFrameLowering`.
Integration role: interface used by BPF subtarget/codegen.
Risks: namespace closing/comment style is sparse; semantics are intentionally bare.
Study notes: ABI assumptions are encoded in constructor parameters.
