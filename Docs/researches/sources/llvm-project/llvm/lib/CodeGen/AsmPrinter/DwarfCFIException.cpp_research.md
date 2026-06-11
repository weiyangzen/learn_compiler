# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCFIException.cpp

Source group: `group-006271-375fc08a579b`
Grouped report: `Docs/researches/groups/group-006271-375fc08a579b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCFIException.cpp`

- Purpose: implements CFI-based DWARF exception/unwind emission for `AsmPrinter`, especially personality and LSDA directives tied to `.cfi_*` output.
- Important symbols/configuration:
  - `addPersonality`: deduplicates used personality functions in `Personalities`.
  - `beginFunction`: computes `shouldEmitPersonality`, `forceEmitPersonality`, `shouldEmitLSDA`, and `shouldEmitCFI` from landing pads, function attrs, target encodings, and CFI section policy.
  - `beginBasicBlockSection`: emits `.cfi_sections` once, starts a CFI proc, and emits personality/LSDA directives for the current section.
  - `endModule`: emits indirect-reference table entries only when the target personality encoding has `DW_EH_PE_indirect`.
  - `endFunction`: only emits the exception table when personality data is actually needed.
- Dependencies: `DwarfException.h`/`EHStreamer` state, `AsmPrinter`, `MachineFunction`, `MCStreamer`, `TargetLoweringObjectFile`, `TargetOptions`, and DWARF encoding constants.
- Integration role: this is the CFI/EH path used after instruction lowering; it translates per-function EH requirements into assembler directives and deferred module-level personality references.
- Risks:
  - SjLj intentionally bypasses most of this path (`usesCFIForEH()` guard).
  - Personality discovery requires the function personality to strip to a `GlobalValue`; non-`GlobalValue` personalities are ignored here.
  - CFI section emission is sticky via `hasEmittedCFISections`; section policy changes later in the module would not be revisited.
- Study notes: the file is basic-block-section aware, so each section gets its own `emitCFIStartProc`/`emitCFIEndProc`; SFrame and forced `.debug_frame` emission are threaded through `emitCFISections`.
