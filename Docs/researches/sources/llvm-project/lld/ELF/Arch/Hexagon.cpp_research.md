# Research: sources/llvm-project/lld/ELF/Arch/Hexagon.cpp

## Purpose
This file implements lld's ELF target support for Qualcomm Hexagon. It provides e_flags merging, relocation scanning and encoding, thunk decisions, PLT/GOT generation, Hexagon attributes-section merging, and late rebinding of GD PLT TLS calls to `__tls_get_addr`.

## Important APIs and Data Structures
- `Hexagon : TargetInfo` is the target implementation. Its constructor configures dynamic relocation kinds, GOT/PLT layout, default 64 KiB page size, TLS relocations, and thunk support.
- `calcEFlags()` chooses the greatest input architecture revision or defaults to `EF_HEXAGON_MACH_V68`.
- `scanSectionImpl()` classifies Hexagon relocations, uses `RelocScan` for generic processing, handles GOT/GOTREL, TLS LE/IE/GD, and records GD PLT relocations for later rebinding.
- `applyMask()` maps packed relocation data bits into sparse instruction fields.
- `InstructionMask`, `r6`, `isDuplex()`, `findMaskR6/R8/R11/R16()` select relocation masks based on instruction form.
- `relocate()` encodes Hexagon relocation results into instruction words or data words.
- `inBranchRange()`, `needsThunk()`, and `getThunkSectionSpacing()` define branch reachability and thunk placement.
- `HexagonAttributesSection` and `mergeAttributesSection()` synthesize a merged `.hexagon.attributes` section.
- `finalizeRelocScan()` creates or reuses `__tls_get_addr` for recorded GD PLT relocations and rebinds them.

## Control Flow
Target setup calls `setHexagonTargetInfo()`.

Relocation scanning loops raw ELF32LE relocations, handles undefined symbols, computes addends, and either immediately processes standard expressions or records specialized relocations. GOTPLT-relative relocations set `ctx.in.gotPlt->hasGotPltOffRel`. GD PLT relocations cannot access the symbol table during parallel scanning, so they are temporarily stored as `R_PLT_PC` against the TLS symbol.

After relocation scanning, `finalizeRelocScan()` walks live input sections. For each recorded GD PLT relocation, it lazily creates an undefined, preemptible, PLT-needed `__tls_get_addr` symbol and changes the relocation symbol to that helper.

During relocation writing, `relocate()` chooses a mask by relocation type and instruction bits, applies range checks for branch relocations, packs the value through `applyMask()`, and ORs it into the instruction. PLT generation writes fixed Hexagon instruction templates and applies PC-relative relocations to GOT offsets.

Attributes merging finds and removes all `SHT_HEXAGON_ATTRIBUTES` input sections, parses them, merges architecture-like tags by maximum and feature-like tags by OR/equality behavior, computes ULEB128 output size, and inserts one synthetic attributes section at the first original position.

## Dependencies
The file depends on lld ELF target, relocation scan, symbol table, output section, synthetic section, thunk, and input-file APIs. It uses LLVM Hexagon ELF constants, attribute parser support, endian accessors, ULEB128 encoding, and atomic GOT/PLT flags.

Relocation scanning is template-based for `ELF32LE`, matching Hexagon's ELF format here.

## Integration Points
- Dynamic relocation choices integrate with `.got`, `.got.plt`, `.plt`, TLS dynamic relocations, and `__tls_get_addr`.
- Thunk creation uses `needsThunk()`, `inBranchRange()`, and `getThunkSectionSpacing()` for Hexagon branch relocations.
- `mergeHexagonAttributesSections()` mutates `ctx.inputSections` before output layout by replacing many attributes sections with one merged synthetic section.
- PLT writers use `ctx.in.gotPlt` and `ctx.in.plt` addresses and target relocation helpers.

## Risks
- Relocation masks are instruction-form dependent. Unknown or newly introduced instruction encodings can trigger diagnostics or be encoded incorrectly if tables are stale.
- Many relocation encodings OR into existing words; callers must ensure fields are clear or compatible before relocation.
- GD PLT rebinding is split between parallel scan and single-threaded finalization. Missing the finalization step would leave relocations pointed at the wrong TLS symbol.
- Attributes merging uses different merge policies per tag. Incorrect policy can misrepresent required CPU/HVX features.
- Branch-range checks use shifted offsets and must match Hexagon branch encoding exactly.

## Test/Build Signals
- Tests should cover mask selection for duplex and non-duplex instructions, all branch relocation ranges, GOT/GOTREL/TLS relocations, GD PLT rebinding to `__tls_get_addr`, PLT byte sequences, and dynamic relocation selection.
- Attribute tests should link multiple `.hexagon.attributes` inputs and verify max/OR merge behavior plus output encoding.
- Build signals are successful compilation with Hexagon attribute parser headers and ELF32LE relocation-scan instantiation.
