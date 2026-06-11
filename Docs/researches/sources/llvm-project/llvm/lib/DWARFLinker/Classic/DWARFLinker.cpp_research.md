# Research: sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFLinker.cpp

Source group: `group-006318-d7f8f6082883`
Grouped report: `Docs/researches/groups/group-006318-d7f8f6082883_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Classic/DWARFLinker.cpp`
- Core of the classic DWARF linker: selects which DIEs survive, resolves cross-DIE/CU references, clones kept DIEs, rewrites line/range/location data, emits accelerator inputs, patches frame info, and orchestrates per-object linking.
- Important symbols: `resolveDIEReference`, `analyzeContextInfo`, `lookForDIEsToKeep`, `shouldKeep*DIE`, `DIECloner::{cloneAttribute, cloneDIE, cloneExpression}`, `generateUnitRanges`, `generateUnitLocations`, `generateLineTableForUnit`, `patchFrameInfoForObject`, `link`, `cloneModuleUnit`.
- Configuration pivots heavily on `Options`: `Update` switches from relinking to mostly copying/preserving tables, `NoODR` disables canonical DeclContext-based uniquing, `Threads` enables split analyze/clone pipelines, `AccelTables` controls emitted name/type indices, `ParseableSwiftInterfaces` enables Swift imported-module tracking, and `Statistics` prints debug_info size deltas.
- Key dependencies are `CompileUnit`, `DeclContextTree`, `DwarfStreamer`, DWARF parsing classes (`DWARFContext`, `DWARFDie`, `DWARFExpression`, line/macro/range APIs), and relocation/address mapping via `AddressesMap`.
- Integration role: this is the classic implementation’s control plane and transformation engine; other files mainly provide state containers (`CompileUnit`), ODR context construction, or emission services consumed here.
- Risks: many mode-specific branches (`Update` vs normal, DWARF v4/v5, module vs non-module) make offset/patch correctness fragile; forward references rely on deferred fixups; `DW_AT_LLVM_stmt_sequence` rewriting is subtle; unsupported forms/opcodes are silently dropped with warnings; concurrency correctness depends on the `ModulesEndOffset` snapshot and ordered analyze/clone handoff.
- Study notes: the code avoids recursion with explicit worklists; ODR pruning is driven by `DeclContext` identity plus canonical DIE offsets; address-index forms (`addrx`, `constx`, `rnglistx`, `loclistx`) are often rewritten into relocated concrete forms because the classic linker does not preserve a general input `.debug_addr` model outside specific DWARF5 output paths.
