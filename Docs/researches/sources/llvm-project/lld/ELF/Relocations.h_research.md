# Research: sources/llvm-project/lld/ELF/Relocations.h

## Purpose

This header declares the target-independent relocation model for ELF lld and the public entry points for relocation scanning, undefined-symbol diagnostics, post-scan materialization, GOT insertion, thunk creation, CREL iteration, and no-cross-reference validation. It is the shared relocation contract used by the scanner implementation, target hooks, input sections, synthetic relocation sections, and writer phases.

## Important APIs/Data Structures

`RelType` wraps raw target relocation numbers while remaining implicitly convertible to `uint32_t`.

`RelExpr` is the target-independent relocation expression enum. It covers common absolute, PC-relative, GOT, PLT, TLS, TLSDESC, relaxation, size, and target-specific abstract expressions for AArch64, ARM, MIPS, PPC, RISC-V, and LoongArch.

`Relocation` stores the normalized relocation to apply later: expression, raw type, input offset, addend, and target symbol.

`JumpInstrMod` records jump-instruction modification metadata used by basic-block jump relaxation.

Public functions include `scanRelocations`, `checkNoCrossRefs`, `reportUndefinedSymbols`, `maybeReportUndefined`, `postScanRelocations`, `addGotEntry`, `isAbsolute`, `getIRelativeSection`, and `needsGot`.

`ThunkCreator` owns state for iterative thunk placement and relocation redirection, including maps keyed by symbol/addend or section/offset/addend, created thunk records, landing pads, and per-input-section thunk sections.

`RelocsCrel` and `Relocs` provide allocation-free iteration over CREL, REL, and RELA relocation formats. `getAddend` overloads normalize addend extraction.

## Control Flow

The declared relocation flow is scan, diagnose, post-scan, thunk, and final validation. `scanRelocations` populates per-section `Relocation` lists and symbol flags. `reportUndefinedSymbols` flushes buffered undefined diagnostics. `postScanRelocations` creates synthetic GOT/PLT/TLS/copy-relocation data based on accumulated symbol flags. `ThunkCreator::createThunks` is called iteratively after layout estimates are available. `checkNoCrossRefs` performs script-requested relocation reference validation.

## Dependencies

The header depends on lld common aliases, LLVM `DenseMap`, STL extras, ELF object types, and standard vectors. It forward-declares most ELF linker classes to avoid heavy dependencies. Within this subset, `RelocScan.h` consumes `RelExpr`, `Relocation`, `Relocs`, and addend helpers, while `Relocations.cpp` implements the declarations and uses `OutputSections.h` during thunk and cross-reference processing.

## Integration Points

`RelExpr` is the bridge from target-specific relocation numbers to generic linker decisions. `Relocation` entries are later consumed by input-section writing. `ThunkCreator` connects relocation range analysis with output-section command lists. CREL support connects relocation scanning and output-section CREL finalization. Undefined-symbol reporting integrates scanner context with user diagnostics.

## Risks

Adding or changing a `RelExpr` requires keeping bitmask membership helpers, target mappings, scan logic, and relocation application aligned. `RelocsCrel` deliberately omits error checking for speed, so malformed CREL input must be handled before or around this path. Thunk keys must preserve addends and aliases correctly or branch redirection can become incorrect. Symbol flags set during scanning are shared across parallel scanning, so atomic and lock boundaries matter.

## Test/Build Signals

Template declarations and instantiations in `Relocations.cpp` cover all ELF variants. Important test signals include GOT/PLT/TLS/TLSDESC decisions, undefined-symbol diagnostics, copy relocations, ifunc handling, CREL decoding, relocation addend extraction for REL/RELA/CREL, range-extension thunk convergence, and linker-script `NOCROSSREFS` checks.
