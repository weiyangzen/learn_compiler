# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinter.cpp

Source group: `group-006269-e399309426cb`
Grouped report: `Docs/researches/groups/group-006269-e399309426cb_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinter.cpp`
- Purpose: core implementation of `llvm::AsmPrinter`, the machine-code-to-MC/assembly bridge. It owns module/function lifecycle, symbol/section emission, constant lowering, function body printing, metadata sections, aliases/ifuncs, and target/debug/EH handler coordination.
- Important symbols/configuration:
  - CLI flags: `pgo-analysis-map`, `pgo-analysis-map-emit-bb-sections-cfg`, `basic-block-address-map-skip-bb-entries`, `emit-jump-table-sizes-section`, `asm-print-latency`, `stack-usage-file`.
  - `AddrLabelMap` and `AddrLabelMapCallbackPtr`: track `BasicBlock` address-taken labels across deletion/RAUW, preventing dangling block-address references.
  - Lifecycle hooks: `doInitialization`, `SetupMachineFunction`, `emitFunctionHeader`, `emitFunctionBody`, `doFinalization`.
  - Section/symbol emitters: `emitGlobalVariable`, `emitGlobalAlias`, `emitGlobalIFunc`, `emitConstantPool`, `emitJumpTableInfo`, `emitBBAddrMapSection`, `emitPCSections`, `emitStackSizeSection`, `emitCallGraphSection`, `emitPatchableFunctionEntries`.
  - Constant lowering/emission: `lowerConstant`, `emitGlobalConstantImpl`, repeated-byte detection, large-int/FP/vector emission, GOT-equivalent optimization via `computeGlobalGOTEquivs` and `handleIndirectSymViaGOTPCRel`.
- Dependencies visible here: extensive coupling to LLVM IR (`GlobalValue`, `ConstantExpr`, metadata), CodeGen (`MachineFunction`, `MachineInstr`, CFG/profile analyses, GC, stack maps), MC (`MCStreamer`, `MCSection`, `MCSymbol`, `MCExpr`), object-format helpers (`TargetLoweringObjectFile`), and target-specific EH/debug handlers (`DwarfDebug`, `CodeViewDebug`, `WinException`, `WasmException`, `WinCFGuard`).
- Integration role: this is the central assembler-print backend layer. Targets subclass/override pieces like instruction emission, function descriptors, inline-asm details, jump-table lowering, and special section behavior; analysis manager setup helpers at the end wire it into old/new pass managers.
- Risks:
  - Object-format branching is dense and correctness-sensitive: ELF/COFF/Mach-O/XCOFF/AIX/SPIR-V/Wasm all have special paths.
  - Label/range bookkeeping is fragile: `CurrentFnBegin/End`, `MBBSectionRanges`, callsite-end symbols, deleted block labels, and function-size directives must stay consistent.
  - Constant lowering accepts only a restricted `ConstantExpr` subset; unsupported IR initializers become hard errors late in emission.
  - GOT-equivalent optimization mutates emission behavior based on later use accounting; subtle miscounts could cause omitted globals or missed folding.
  - Memtag global rewriting in `doFinalization` mutates IR objects late, including replacement/padding/alignment.
- Study notes:
  - Read in order: module init/finalization, function setup/header/body, then globals/constants.
  - The file mixes policy and mechanics; focus first on high-level control flow, then on format-specific branches.
  - `Handlers`/`EHHandlers` are the extension seam for debug/EH side channels; many “extra” emissions happen through them rather than directly.
