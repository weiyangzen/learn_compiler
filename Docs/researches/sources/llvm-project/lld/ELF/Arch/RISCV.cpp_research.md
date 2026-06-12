# Research: sources/llvm-project/lld/ELF/Arch/RISCV.cpp

## Purpose

This file implements lld ELF target support for RISC-V, including ELF header flag merging, dynamic relocation selection, GOT/PLT layout, relocation scanning and application, linker relaxation, synthetic alignment relocations for relocatable links, and merging of `.riscv.attributes` sections. It is one of the more stateful architecture backends because RISC-V relaxation can shrink instructions and section contents across multiple passes.

## Important APIs/data structures

The central type is the anonymous `RISCV final : public TargetInfo`. It overrides target hooks such as `calcEFlags`, `getImplicitAddend`, `writeGotHeader`, `writeGotPlt`, `writeIgotPlt`, `writePltHeader`, `writePlt`, `scanSection`, `getDynRel`, `getRelExpr`, `relocate`, `relocateAlloc`, `relaxOnce`, `synthesizeAlign`, and `finalizeRelax`.

Helper instruction encoders and bit mutators include `hi20`, `lo12`, `itype`, `rtype`, `utype`, `extractBits`, `setLO12_I`, and `setLO12_S`. Internal relocation numbers `INTERNAL_R_RISCV_GPREL_*` and `INTERNAL_R_RISCV_X0REL_*` represent linker-created relaxation states that are not psABI relocation numbers.

`RISCVAttributesSection` is a `SyntheticSection` used to emit a merged `.riscv.attributes` section. It stores integer and string attributes in `DenseMap`s and computes its own serialized size. `RISCV::baseSec` and `RISCV::synthesizedAligns` hold temporary state for synthesized `R_RISCV_ALIGN` relocations during relocatable output.

## Control flow

Construction initializes relocation kinds, GOT/PLT entry sizes, TLSDESC support, and 32-bit versus 64-bit symbolic/TLS relocation choices. `calcEFlags` walks object files, ORs in `EF_RISCV_RVC`, and reports incompatible float ABI or RVE flags.

`scanSectionImpl` is the relocation classification pass. It resolves symbols, checks undefined references, obtains addends, maps relocation types to `RelExpr`s or `RelocScan` helper calls, records relaxation hints, handles TLS/TLSDESC forms, and sorts relocations by offset so later PC-relative HI/LO and relaxation searches are efficient.

`relocate` applies individual relocations by rewriting immediate fields or data slots with range/alignment checks. `relocateAlloc` adds RISC-V-specific handling around relaxation and TLSDESC-to-LE sequences before normal relocation. `relaxOnce` initializes symbol anchors on the first pass, scans executable output sections, and calls the local `relax` helper for sections with relaxation metadata. `finalizeRelax` rebuilds section contents after all passes by removing bytes, rewriting relaxed instructions, and adjusting relocation offsets and types.

For `-r`, `synthesizeAlign` can insert synthetic `R_RISCV_ALIGN` relocations when input sections without assembler relaxation metadata still need safe alignment in a later link. Attribute merging is driven by `mergeRISCVAttributesSections`, which removes all input `SHT_RISCV_ATTRIBUTES` sections and inserts one merged synthetic replacement at the first original position.

## Dependencies

The implementation depends on ELF core linker types from `InputFiles.h`, `OutputSections.h`, `RelocScan.h`, `Symbols.h`, `SyntheticSections.h`, and `Target.h`. It uses LLVM ELF constants, RISC-V attribute parsing, LEB128 encoding, time profiling, and `RISCVISAInfo`/extension maps from LLVM support and target parser libraries.

## Integration points

`elf::setRISCVTargetInfo` installs this backend in `Ctx::target`. `mergeRISCVAttributesSections` is called by the broader ELF pipeline when RISC-V attributes need canonicalization. The backend cooperates with `RelocScan`, `InputSection::relocations`, `RelaxAux`, synthetic GOT/PLT sections in `ctx.in`, symbol anchors such as `ctx.sym.riscvGlobalPointer`, and the writer relaxation loop through `TargetInfo` virtual hooks.

## Risks

Relaxation is sensitive to byte-accurate instruction formats, relocation ordering, repeated pass convergence, and section-size deltas. Incorrect GP/X0 relaxation or PC-relative HI/LO association can silently produce wrong code. Attribute merging has ABI compatibility risk, especially for stack alignment, atomic ABI, and extension-version selection. TLSDESC and TLS transformations depend on exact instruction sequences and on shared versus executable link mode.

## Test/build signals

This file is built into `lldELF` by `sources/llvm-project/lld/ELF/CMakeLists.txt`. Useful validation signals are RISC-V ELF relocation tests, relaxation pass tests, TLS/TLSDESC tests, `.riscv.attributes` merge tests, `ld.lld -r` alignment-relocation tests, and cross checks against `llvm-readelf`/`llvm-objdump` for PLT, GOT, dynamic relocations, and final instruction encodings.
