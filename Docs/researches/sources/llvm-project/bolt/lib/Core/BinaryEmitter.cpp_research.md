# Research: sources/llvm-project/bolt/lib/Core/BinaryEmitter.cpp

## Purpose
`BinaryEmitter.cpp` implements BOLT's final code and data emission layer. It converts optimized `BinaryFunction` layouts, jump tables, exception metadata, debug line records, runtime library payloads, and relocated data sections into an `MCStreamer` object stream. The file is the bridge from BOLT's internal `BinaryContext`/`BinaryFunction` model to concrete emitted sections, labels, CFI records, LSDA tables, jump-table bytes, and address maps.

## Important APIs/Data Structures
- `emitBinaryContext(MCStreamer &, BinaryContext &, StringRef)`: public entry point that constructs a local `BinaryEmitter` and emits the whole binary context.
- `emitFunctionBody(MCStreamer &, BinaryFunction &, FunctionFragment &, bool)`: public helper for emitting only one function fragment body, optionally code-only.
- Anonymous `BinaryEmitter`: owns `MCStreamer &Streamer` and `BinaryContext &BC`; central methods are `emitAll`, `emitFunctions`, `emitFunction`, `emitFunctionBody`, `emitConstantIslands`, `emitJumpTables`, `emitJumpTable`, `emitCFIInstruction`, `emitLSDA`, and debug-line helpers.
- Command-line controls include `align-blocks`, hidden function padding options, `mark-funcs`, `print-jump-tables`, and x86 branch-boundary hot-only behavior; it also consumes external options such as `JumpTables`, `PreserveBlocksAlignment`, `UpdateDebugSections`, `AlignText`, `HotText`, and `PrintCacheMetrics`.
- `JumpTable` emission distinguishes normal absolute entries from PIC entries and can choose hot/cold read-only sections based on table counts and function hotness.
- Debug-line emission uses `ClusteredRows`, `DebugLineTableRowRef`, `DWARFUnit`, `DwarfLineTable`, and `MCLineSection` to regenerate line programs for emitted and relevant unprocessed functions.

## Control Flow
Emission starts in `emitAll`: initialize streamer sections, optionally force DWARF line sections allocatable for ELF debug updates, emit runtime-library code, align the text section, emit functions, emit regenerated debug line tables, emit data sections with relocations, and finally emit the ELF address map.

`emitFunctions` walks `BC.getOutputBinaryFunctions()` in output order. It emits hot text boundary labels when requested, toggles MC auto-padding for cold/unprofiled code under x86 erratum mitigation settings, emits the main function fragment, then emits split fragments if present and non-empty or if constant islands require materialization. Successfully emitted functions are marked emitted.

`emitFunction` switches to the fragment's code section, applies function alignment and user-requested pre-padding, emits primary or fragment symbols, starts CFI/FDE state when needed, optionally injects a debug trap marker, calls `emitFunctionBody`, emits post-padding/trap fill, ends CFI, labels the function end, emits ELF size directives, emits debug-line end markers, emits LSDA ranges, and emits jump tables for the main fragment.

`emitFunctionBody` iterates the fragment's basic blocks in layout order, emits block labels and secondary entry labels, emits line labels/address-translation labels, expands CFI pseudo instructions, preserves sized x86 NOP encodings, and streams each real instruction. After the code, it emits constant-island data unless code-only mode was requested.

`emitConstantIslands` emits AArch64 constant-island bytes from the original section, interleaving relocation emission and labels. It handles hot/cold symbols and proxy symbols for islands borrowed from other functions, then recursively emits dependent external islands on behalf of the owning function.

`emitLSDA` writes exception call-site tables for a fragment. It selects LPStart encoding, handles split landing-pad fragments and absolute-address fallback, writes action/type tables, and re-encodes type table entries according to the target DWARF encoding.

## Dependencies
- Depends directly on `BinaryContext`, `BinaryFunction`, `FunctionLayout`, `BinarySection`, `JumpTable`, `DebugData`, `AddressMap`, `RuntimeLibrary`, and relocation support.
- Relies on LLVM MC APIs: `MCStreamer`, `MCSection`, `MCSectionELF`, `MCSymbol`, `MCCFIInstruction`, `MCExpr`, and target streamer state from `MCSubtargetInfo`.
- Relies on DWARF APIs for compile units, line rows, FDE/LSDA encodings, and line table reconstruction.
- Uses `BinaryFunction` data produced by disassembly/CFG/profile passes: fragments, labels, CFI maps, call-site ranges, constant-island metadata, secondary entry points, address translation requirements, and jump tables.

## Integration Points
- Called near the end of the BOLT pipeline after function ordering, layout, splitting, branch fixing, and debug/profile transformations.
- Consumes `BC.shouldEmit`, `BC.getOutputBinaryFunctions`, `BC.getCodeSection`, `BC.sections`, and `BinarySection::emitAsData` to coordinate code/data output.
- Coordinates with `BinaryFunction.cpp` output metadata: emitted labels become the symbols later resolved by linker/output-address updates.
- Integrates with debug-update code by adding line entries during instruction emission and copying original line sequences for unprocessed functions in CUs affected by emitted code.
- Integrates with jump-table processing from `BinaryFunction` and `JumpTable`: in basic mode the original table is updated, while move/split/aggressive modes stream new table data into hot/cold rodata sections.

## Risks
- Emission order and label placement are correctness-critical: misplaced function, block, LSDA, constant-island, or jump-table labels can corrupt relocations, exceptions, or debug ranges.
- Constant-island emission has complex hot/cold and proxy-symbol handling; missing a proxy or dependency can leave AArch64 references unresolved or pointing at the wrong fragment.
- `emitLSDA` has special handling for split landing-pad fragments and PIE/fixed-address cases; LPStart offset mistakes can make C++ exception dispatch misinterpret landing pad zero as no landing pad.
- Debug line regeneration deduplicates entries by location fields and may need to insert inlined-code rows into multiple CUs; CU mapping mistakes could drop or duplicate source locations.
- User-requested padding exits on unsupported non-relocation mode or invalid alignment, so option validation directly affects tool robustness.

## Test/Build Signals
- Covered by building the `LLVMBOLTCore` library target that includes this file.
- Runtime validation signals include successful BOLT emission/linking of optimized binaries, preserved unwinding/exception behavior, valid DWARF line tables with `--update-debug-sections`, and correct execution of binaries using split functions, jump tables, and AArch64 constant islands.
- Useful targeted tests would exercise `--jump-tables` modes, split functions with LSDA, `--align-blocks`, `--preserve-blocks-alignment`, debug-line updates across multiple compile units, and relocation/no-relocation emission paths.
