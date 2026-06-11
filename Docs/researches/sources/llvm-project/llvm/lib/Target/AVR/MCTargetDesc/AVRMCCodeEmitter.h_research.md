# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCCodeEmitter.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCCodeEmitter.h`
Purpose: declares AVR machine-code emission helpers.
Important symbols/configuration: private helpers for load/store post-encoding, branch/immediate/call/memri encoding, and expression lowering.
Dependencies: `MCCodeEmitter`, `AVRFixupKinds`.
Integration role: interface registered in `AVRMCTargetDesc.cpp`.
Risks: correctness hinges on helper/template pairing with TableGen-generated encoder calls.
Study notes: header serves as a roadmap to custom encoding cases.
