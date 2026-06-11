# Research: sources/llvm-project/llvm/lib/Target/AVR/TargetInfo/CMakeLists.txt

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/TargetInfo/CMakeLists.txt`
Purpose: builds the AVR target-info library.
Important symbols/configuration: adds include dirs for generated/parent headers; library `LLVMAVRInfo`; depends on `AVRCommonTableGen`.
Dependencies: `MC`, `Support`.
Integration role: lowest AVR library layer exposing target presence.
Risks: include-directory setup matters for generated headers.
Study notes: separates target-info from MC desc/codegen.
