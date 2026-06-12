# Research: sources/llvm-project/lld/ELF/Arch/Mips.cpp

## Purpose

This file implements lld's ELF MIPS target backend. It handles target setup for all ELF32/ELF64 and endian variants, MIPS-specific synthetic sections, relocation expression classification, GOT/PLT stub emission, thunk decisions for PIC calls, implicit addend extraction, N32/N64 packed relocation chains, microMIPS encoding, relocation writes, and MIPS metadata section merging.

## Important APIs/Data Structures

- `template <class ELFT> class MIPS final : public TargetInfo` is instantiated for `ELF32LE`, `ELF32BE`, `ELF64LE`, and `ELF64BE`.
- `RldMapSection` creates `.rld_map` for executable dynamic links.
- `AbiFlagsSection<ELFT>` merges `.MIPS.abiflags`.
- `OptionsSection<ELFT>` merges N64 `.MIPS.options` register info.
- `ReginfoSection<ELFT>` merges O32/N32 `.reginfo`.
- `getMipsPageAddr()` computes the 64 KiB-biased MIPS page address.
- `getRelExpr()`, `scanSectionImpl()`, `relocate()`, `needsThunk()`, and `usesOnlyLowPageBits()` implement core target behavior.
- Helpers `readShuffle`, `writeShuffle`, and `writeMicroRelocation16` handle microMIPS word ordering and immediate fields.

## Control Flow

Construction sets GOT/PLT sizes, trap instruction, dynamic relocation types, TLS relocations, and whether thunks are needed. `setMipsTargetInfo` chooses the template specialization based on `ctx.arg.ekind`.

`initTargetSpecificSections()` conditionally adds `.rld_map`, then always creates MIPS ABI flags, options, and reginfo synthetic sections. These sections scan existing input sections, mark originals dead, merge register masks and ABI data, and write one output representation.

`scanSection()` obtains REL/RELA records and calls `scanSectionImpl`. For N32, `getMipsN32RelType()` folds adjacent relocations at the same offset into a packed type. The scanner classifies relocations with `getRelExpr`, reports undefined symbols, computes addends, searches for paired low relocations for REL HI16-style addends, and routes TLS GD/LD through MIPS GOT-specific allocation.

`relocate()` normalizes packed N32/N64 chains through `calculateMipsRelChain`, fixes cross-mode regular-MIPS versus microMIPS jumps where supported, applies TLS DTP offset bias, then patches the appropriate immediate or data field. It covers ordinary MIPS and microMIPS branch, GOT, HI/LO, TLS, PC-relative, and 64-bit relocations.

PLT generation writes different instruction sequences for microMIPS, MIPS R6, N32, 64-bit, and 32-bit modes. GOT PLT entries set the low bit for microMIPS.

## Dependencies

The file depends on lld's `InputFiles.h`, `RelocScan.h`, `Symbols.h`, `SyntheticSections.h`, and `Target.h`, plus LLVM ELF constants. It depends on helper functions from the MIPS arch-tree file, including `calcMipsEFlags`, `isMicroMips`, `isMipsR6`, `getMipsFpAbiFlag`, and `isMipsN32Abi`.

It also relies on MIPS-specific state in input files and synthetic sections, including `mipsGp0`, `ctx.in.mipsGot`, and symbol flags used by the generic relocation pipeline.

## Integration Points

- `setMipsTargetInfo(Ctx &)` installs the correct `MIPS<ELFT>` specialization.
- `calcEFlags()` delegates to `calcMipsEFlags<ELFT>`.
- `isMipsPIC<ELFT>()` is exported for thunk decisions and explicit instantiations.
- MIPS synthetic sections participate in input-section lists and replace corresponding input metadata sections.
- The backend integrates with generic lld relocation scanning through `RelocScan`, GOT allocation, PLT writing, and thunk creation.

## Risks

- MIPS REL addend handling is unusually complex because paired relocations may be non-contiguous and require linear search.
- N32/N64 packed relocation-chain support is deliberately limited to known combinations; unsupported combinations produce diagnostics.
- microMIPS little-endian instruction word shuffling is easy to get wrong and affects both implicit addends and writes.
- Cross-mode jump support is partial; unsupported branch forms emit errors.
- PIC thunk decisions depend on both source object flags and target symbol/file attributes.
- Synthetic metadata merging accepts some historic linker quirks but still rejects invalid section sizes and versions.

## Test/Build Signals

Tests should cover all four ELF kind specializations, O32/N32/N64 behavior, `.MIPS.abiflags`, `.MIPS.options`, `.reginfo`, `.rld_map`, PLT output for regular and microMIPS, R6 and non-R6 variants, packed relocation chains, paired HI/LO addends, cross-mode jump diagnostics, TLS GD/LD/IE/LE relocation paths, PIC LA25 thunk creation, and low-page-bit relocation behavior.

Build signals include successful template instantiation for all four ELF kinds and compatibility with the MIPS helper functions defined in `MipsArchTree.cpp`.
