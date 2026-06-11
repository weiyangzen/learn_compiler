# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFCheckAndAdjustIR.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFCheckAndAdjustIR.cpp`
Purpose: validates and post-processes BPF IR before codegen, removing temporary builtins and normalizing memory/address-space patterns.
Important symbols/configuration: `checkIR()` bans relocation globals in PHIs; `removePassThroughBuiltin()`, `removeCompareBuiltin()`, `sinkMinMax()`, `removeGEPBuiltins()`, `insertASpaceCasts()`; `runOnModule()` sequences check then adjust.
Dependencies: `BPFCORE.h`, loop analysis, BPF intrinsics, IR builder/utilities.
Integration role: cleanup pass after earlier verifier/CO-RE-friendly IR transformations, preparing IR for backend lowering.
Risks: several transformations depend on prior passes having inserted specific builtins; `insertASpaceCasts()` clones GEP/cast structure and also rewrites global sections to `.addr_space.N`, which is ABI-visible.
Study notes: this file closes the loop on temporary BPF IR constructs introduced by other passes.
