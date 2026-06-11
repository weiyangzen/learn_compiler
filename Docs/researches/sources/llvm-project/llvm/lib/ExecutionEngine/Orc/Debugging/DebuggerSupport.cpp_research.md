# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebuggerSupport.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Debugging/DebuggerSupport.cpp`
- Purpose: Exposes one entrypoint, `enableDebuggerSupport`, to install debugger-registration plugins on an `LLJIT`.
- Important symbols/configuration: Requires `ObjectLinkingLayer` specifically; requires a process-symbols `JITDylib`; chooses `ELFDebugObjectPlugin` for ELF and `GDBJITDebugInfoRegistrationPlugin` for MachO; rejects unsupported object formats.
- Dependencies: `LLJIT`, `ObjectLinkingLayer`, `ELFDebugObjectPlugin`, `DebuggerSupportPlugin`.
- Integration role: User-facing convenience API that hides the per-format plugin selection.
- Risks: Only works when LLJIT is using JITLink-backed object linking; COFF is unsupported in this visible code.
- Study notes: This file is thin; the real behavior lives in the selected plugins.
