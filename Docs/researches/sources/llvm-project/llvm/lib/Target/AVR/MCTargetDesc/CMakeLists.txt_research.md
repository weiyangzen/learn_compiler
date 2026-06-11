# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/CMakeLists.txt

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/CMakeLists.txt`
Purpose: builds the AVR MC description library.
Important symbols/configuration: library `LLVMAVRDesc` includes asm backend/object writer/streamers/inst printer/MC asm info/code emitter/MC expr/target desc; depends on `AVRCommonTableGen`.
Dependencies: `MC`, `AVRInfo`, `Support`, `TargetParser`.
Integration role: package boundary for all AVR MC support.
Risks: generated-table dependency is mandatory; missing it would break many includes.
Study notes: confirms which files belong to MC desc versus full codegen.
