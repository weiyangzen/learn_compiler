# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCExpr.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCExpr.cpp`
Purpose: implements factory creation for AVR target-specific MC expressions.
Important symbols/configuration: `AVRMCExpr::create()`.
Dependencies: `MCContext` allocator placement-new.
Integration role: tiny construction helper used by parser and MC layers.
Risks: none visible; logic lives elsewhere.
Study notes: minimal file.
