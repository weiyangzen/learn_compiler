# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFTargetLoweringObjectFile.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFTargetLoweringObjectFile.h`
Declares the ELF object-file lowering specialization for BPF. Its only override is jump-table section selection, so it is a minimal but ABI-relevant interface. Use it together with the `.cpp` to understand where BPF-specific section policy lives. No algorithmic complexity here.
