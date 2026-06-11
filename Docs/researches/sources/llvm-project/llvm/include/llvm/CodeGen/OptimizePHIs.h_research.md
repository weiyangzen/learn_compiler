# Research: sources/llvm-project/llvm/include/llvm/CodeGen/OptimizePHIs.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/OptimizePHIs.h`
- Purpose: declares the new-PM machine PHI optimization pass.
- Important symbols: `OptimizePHIsPass::run`.
- Dependencies: `MachinePassManager.h`.
- Integration role: pass wrapper for backend PHI cleanups after legalization/other machine transforms.
- Risks: no visible configuration or required properties; callers rely on pipeline placement.
- Study notes: header is purely pass surface.
