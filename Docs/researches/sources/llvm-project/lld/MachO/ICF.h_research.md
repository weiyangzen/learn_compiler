# Research: sources/llvm-project/lld/MachO/ICF.h

## Purpose
Declares Mach-O Identical Code Folding entry points and address-significance helpers. It exposes the operations used by the driver and symbol handling without publishing the internal equivalence-class algorithm.

## Important APIs and Data Structures
Public functions are `markAddrSigSymbols()`, `markSymAsAddrSig(Symbol *)`, `foldIdenticalSections(bool onlyCfStrings)`, and `getBodyForThunkFoldedSym(Defined *)`. The header forward-declares `Symbol` and `Defined`.

## Control Flow
The header itself contains no algorithm. The intended sequence is: mark address-significant symbols when safe ICF modes require it, fold identical sections or only CFStrings depending on config, and resolve thunk-folded symbols back to their real body when later consumers need canonical function bodies.

## Dependencies
Includes `InputFiles.h`, LLD LLVM aliases, and `<vector>`. Implementation depends on config, input sections, symbols, target-specific safe-thunk hooks, and parallel utilities.

## Integration Points
`Driver.cpp` calls `markAddrSigSymbols()` for safe ICF modes and `foldIdenticalSections()` after literal folding. Symbol/table/writer paths can call `getBodyForThunkFoldedSym()` for `safe_thunks` results. `ConcatOutputSection` and target files provide thunk and section mechanics that ICF relies on.

## Risks
The boolean `onlyCfStrings` changes behavior substantially: it enables a limited dedup path even when full ICF is disabled. Safe-thunk mode is architecture-limited in the driver, so callers should not bypass config validation. The API assumes global linker state has already been populated.

## Test and Build Signals
Signals include full ICF tests, CFString-only dedup tests, address-significance table handling, `--icf=safe`, `--icf=safe_thunks`, and symbol resolution for thunk-folded functions.
