# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/UnwindInfoManager.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/UnwindInfoManager.h`
Purpose: declares a process-global manager for dynamic unwind-section registration and lookup, especially for libunwind’s dynamic callback model. Important symbols/config: `UnwindSections`, `TryEnable`, `addBootstrapSymbols`, `registerSections`, `deregisterSections`, and internal `UWSecs` map keyed by address. Dependencies/integration: bridges ORC-linked code ranges and unwind metadata registration, especially on platforms with compact unwind support. Risks/study notes: global enablement and callback availability are platform-dependent; keyed lookup by address range means section-registration precision is critical.
