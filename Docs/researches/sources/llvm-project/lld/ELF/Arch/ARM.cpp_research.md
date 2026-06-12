# Research: sources/llvm-project/lld/ELF/Arch/ARM.cpp

## Purpose
This file implements lld's ELF target support for 32-bit ARM. It covers e_flags calculation, target-specific synthetic sections, relocation scanning and writing, PLT/GOT generation, thunk decisions and branch ranges, mapping-symbol management, BE8 instruction conversion, and Cortex-M Security Extensions (CMSE) secure-gateway import/export handling.

## Important APIs and Data Structures
- `ARM : TargetInfo` is the main target implementation. Its constructor sets dynamic relocation types, PLT sizes, TLS relocation types, trap bytes, default page size, and thunk support.
- `CodeState` models mapping-symbol state as data, Thumb, or ARM for BE8 conversion.
- `sectionMap` records ARM/Thumb/data mapping symbols for executable sections.
- `CmseSGVeneer` and `ArmCmseSGSection` model secure-gateway veneer entries in `.gnu.sgstubs`.
- `calcEFlags()` emits EABI v5, floating-point ABI flags, and optional BE8 flag.
- `scanSectionImpl()` classifies ARM relocations into lld expressions and handles PLT, GOT, GOT-relative, SB-relative, target1/target2 policy, and TLS relocations.
- `relocate()` writes ARM and Thumb relocation encodings, including branch interworking, MOVW/MOVT, ALU group relocations, LDR literal groups, and Thumb PC-relative immediates.
- `getImplicitAddend()` decodes addends from ARM and Thumb instruction fields and 32-bit data relocations.
- Mapping-symbol helpers collect, sort, and record `$a`, `$t`, and `$d` symbols for input and synthetic sections.
- CMSE helpers import existing symbols, validate `__acle_se_` pairs, redirect secure-state references, synthesize veneers, and write an import-library ELF object.

## Control Flow
Target setup calls `setARMTargetInfo()`. `initTargetSpecificSections()` creates `ArmCmseSGSection` and appends it to `ctx.inputSections`.

Relocation scanning dispatches by output endian kind. `scanSectionImpl()` loops raw relocations, reports undefined symbols, obtains addends, selects a `RelExpr`, invokes specialized `RelocScan` handlers, and records relocations for later writing.

PLT writing chooses Thumb PLTs only when Thumb-2 is available and ARM ISA is not. ARM PLT header and entries use compact sequences when GOT/PLT offsets fit and long forms otherwise. Synthetic mapping symbols are added to PLT code/data regions.

Thunk decisions combine range checks with ARM/Thumb interworking requirements. `needsThunk()` considers undefined weak symbols, ARM-to-Thumb and Thumb-to-ARM state changes, PLT state, BLX availability, and branch range. `getThunkSectionSpacing()` selects pre-created thunk spacing based on branch encoding support.

Mapping-symbol flow collects symbols from object files and synthetic sections, sorts them, and uses them in `convertArmInstructionstoBE8()` to byte-swap only instruction ranges in BE8 output while leaving literal data untouched.

CMSE flow starts with `ObjFile<ELFT>::importCmseSymbols()` for input import libraries, then `processArmCmseSymbols()` finds `__acle_se_` and entry-function pairs and rewrites object symbol references to the special symbol. `ArmCmseSGSection` builds veneers, preserves fixed addresses from prior import libraries, warns about removed or newly introduced entries, writes SG+B.W veneers, and rewrites public entry symbols to point into `.gnu.sgstubs`. `writeARMCmseImportLib()` emits a relocatable ELF object containing absolute secure-gateway entry symbols.

## Dependencies
This file depends on lld ELF target infrastructure, relocation scanning, symbol table APIs, output and synthetic sections, filesystem output buffers, object-file templates, and LLVM endian helpers. It uses ARM ELF relocation constants, ARM command-line arguments such as VFP ABI, BE8, target1/target2 policy, ISA feature flags, and CMSE options.

CMSE output depends on string table and symbol table synthetic sections plus `FileOutputBuffer`. BE8 conversion depends on accurate mapping symbols.

## Integration Points
- Target registration through `setARMTargetInfo()`.
- Dynamic relocations, GOT, PLT, IPLT, and TLS sections are configured through `TargetInfo` fields.
- Thunk generation uses `needsThunk()`, `inBranchRange()`, and `getThunkSectionSpacing()`.
- ARM erratum code and BE8 conversion both rely on mapping-symbol conventions.
- CMSE processing interacts with `ctx.symtab->cmseImportLib`, `cmseSymMap`, `inCMSEOutImpLib`, `.gnu.sgstubs`, and output import-library options.

## Risks
- ARM/Thumb interworking is subtle. Incorrect symbol type handling or bit-0 interpretation can produce wrong BL/BLX choices.
- Many relocation encodings share instruction fields with different range and alignment rules; mask or endian errors can corrupt output.
- BE8 conversion depends entirely on mapping symbols. Incorrect symbols can swap literal data or leave instructions in the wrong byte order.
- CMSE must preserve secure-gateway addresses across links. Sorting, partitioning, or start-address mismatches can break ABI stability.
- `useThumbPLTs()` decisions affect branch state and thunk requirements throughout the link.

## Test/Build Signals
- Tests should cover e_flags, soft/hard-float ABI flags, BE8 conversion, ARM and Thumb PLT generation, branch range and interworking thunks, target1/target2 policies, TLS relocations, MOVW/MOVT addends, group relocations, and diagnostics for non-`STT_FUNC` interworking.
- CMSE tests should cover import-library parsing, invalid import symbols, veneer creation, address preservation, missing/removed entries, reference redirection, and output import-library generation.
- Build signals include successful template instantiation for `writeARMCmseImportLib` and `importCmseSymbols` across LE/BE and 32/64 ELF variants used by the file.
