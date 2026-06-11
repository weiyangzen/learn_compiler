# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/UnwindInfoManager.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/UnwindInfoManager.cpp`
Purpose: Apple-oriented registry for dynamic unwind info sections, exposing register/deregister actions to ORC. Important symbols are exported wrapper helpers `llvm_orc_rt_alt_UnwindInfoManager_register` / `_deregister`, singleton `Instance`, `TryEnable`, `addBootstrapSymbols`, `registerSectionsImpl`, `deregisterSectionsImpl`, and `findSections`. Dependencies include `dlsym` for `__unw_add/remove_find_dynamic_unwind_sections`, shared bridge names, and mutex-protected range maps. Risks/study notes: this is only enabled on Apple when runtime hooks exist, uses a global singleton, and keys lookups by code-range start addresses, so callers must register/deregister consistent ranges.
