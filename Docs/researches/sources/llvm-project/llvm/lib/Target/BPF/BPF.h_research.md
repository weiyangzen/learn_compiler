# Research: sources/llvm-project/llvm/lib/Target/BPF/BPF.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPF.h`
Purpose: top-level BPF backend declarations for passes, selectors, and shared target entrypoints.
Important symbols/configuration: pass factory declarations, `BPF_TRAP` symbol name, new-pass-manager pass classes like `BPFAbstractMemberAccessPass`, `BPFIRPeepholePass`, `BPFASpaceCastSimplifyPass`, `BPFAdjustOptPass`, `BPFPreserveStaticOffsetPass`.
Dependencies: `BPFMCTargetDesc`, LLVM pass infrastructure, `TargetMachine`.
Integration role: common umbrella header for BPF backend components and pass registration.
Risks: mixes legacy and new pass manager APIs; callers need the right pass pipeline context.
Study notes: use this as the index of major BPF target passes.
