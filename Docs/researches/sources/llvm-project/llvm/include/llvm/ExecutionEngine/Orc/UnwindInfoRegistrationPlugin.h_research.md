# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/UnwindInfoRegistrationPlugin.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/UnwindInfoRegistrationPlugin.h`
Purpose: declares a `LinkGraphLinkingLayer::Plugin` that injects libunwind registration and deregistration actions for linked code. Important symbols/config: `Create`, `modifyPassConfig`, `addUnwindInfoRegistrationActions`, stored `Register`/`Deregister` executor addresses, and synthesized `DSOBaseName`. Dependencies/integration: attaches to JITLink pass configuration and relies on executor-side unwind registration entrypoints. Risks/study notes: `notify*` hooks are mostly no-ops here, so the real behavior is in pass modification; the plugin’s correctness depends on locating code/unwind sections and generating matching cleanup actions.
