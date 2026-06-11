# Research: sources/llvm-project/llvm/lib/CodeGen/InsertCodePrefetch.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InsertCodePrefetch.cpp`
- Purpose: machine-function pass that injects code-prefetch hints and marks prefetch targets using basic-block-section profile data.
- Important symbols: `getPrefetchTargetSymbolName()` builds the cross-module symbol name; `setPrefetchTargets()` groups target callsite indices by `UniqueBBID`; `insertPrefetchHints()` inserts target-specific prefetch instructions through `TargetInstrInfo::insertCodePrefetchInstr`.
- Dependencies: requires `BasicBlockSectionsProfileReaderWrapperPass`; relies on BB-section profile types (`CallsiteID`, `PrefetchHint`, `UniqueBBID`), `MachineFunction::setPrefetchTargets`, ELF symbol APIs (`MCSymbolELF`), and target hooks in `TargetInstrInfo`.
- Integration role: runs only when BB sections are in `List` mode and profile hash matches, preparing both machine IR and later `AsmPrinter` output by attaching prefetch-target metadata/symbols.
- ELF-specific behavior: when prefetch targets refer to functions not defined in the current module, it emits a weak fallback symbol immediately after the prefetch instruction so relocation remains valid and degrades to prefetching the next address.
- Risks: correctness depends on profile-reader consistency, callsite numbering within a block, and backend support for `insertCodePrefetchInstr`; if the target hook is absent or mismatched, this pass cannot realize hints.
- Study notes: the pass does two distinct jobs: annotate target positions for symbol emission, then insert use-site prefetch instructions sorted by per-block callsite index.
