# Research: sources/llvm-project/lld/ELF/Arch/SystemZ.cpp

## Purpose

This file implements lld ELF target support for IBM System z/s390x. It defines the target’s relocation expression mapping, GOT/PLT initialization, implicit addend reading, relocation scanning, TLS optimizations, GOT relaxation, and final relocation writing.

## Important APIs/data structures

The anonymous `SystemZ : public TargetInfo` overrides `getRelExpr`, `getDynRel`, `writeGotHeader`, `writeGotPlt`, `writeIgotPlt`, `writePltHeader`, `addPltHeaderSymbols`, `writePlt`, `scanSection`, `adjustGotPcExpr`, `relaxOnce`, `relocate`, and `getImplicitAddend`.

Private helpers `relaxGot` and `relaxTlsGdCall` rewrite instruction sequences for GOTENT and TLS GD/LD optimizations. The constructor initializes s390x relocation numbers, GOT/PLT sizes, TLS relocation kinds, a NOP-based `trapInstr`, and the default image base.

## Control flow

The target constructor establishes s390x ABI constants: big-endian 64-bit GOT entries, a three-entry GOT header, 32-byte PLT/IPLT entries, and dynamic relocation kinds.

`scanSectionImpl` classifies relocations. It first skips a special `R_390_PLT32DBL` that precedes TLS GD/LD call relocations in executable links so `__tls_get_offset` is not reported spuriously. It then resolves symbols, obtains addends, maps relocation types to expressions, and dispatches TLS relocations through `RelocScan` helpers. GOT and GOTPLT forms set GOT offset flags where needed.

`adjustGotPcExpr` speculatively relaxes `R_390_GOTENT` with addend 2 from a GOT load to a direct `larl` expression. `relaxOnce` validates that speculative decision after layout by checking range and alignment; if invalid, it creates a GOT entry and restores `R_GOT_PC`.

`relocate` first handles special expressions and TLS call rewrites, then writes fields for 8-, 12-, 16-, 20-, 24-, 32-, and 64-bit relocation forms. Double-word branch relocations validate two-byte alignment and write shifted displacement fields.

## Dependencies

The file depends on `OutputSections.h`, `RelocScan.h`, `Symbols.h`, `SyntheticSections.h`, `Target.h`, LLVM ELF constants, and LLVM endian helpers. It relies heavily on generic lld functions such as `addGotEntry`, `checkInt`, `checkUInt`, `checkAlignment`, and `scanSection1`.

## Integration points

`elf::setSystemZTargetInfo` registers the backend. `addPltHeaderSymbols` forces GOT creation because the PLT header references `_GLOBAL_OFFSET_TABLE_`. `scanSectionImpl` feeds `InputSectionBase::relocations`; `relaxOnce` may allocate symbol aux data and GOT entries after layout; `relocate` and PLT writers are called by the final writer.

## Risks

SystemZ uses many instruction formats with field widths and halfword-shifted displacements, so range and alignment handling are high risk. TLS GD/LD relaxation depends on exact assembler relocation ordering and exact `brasl` sequences. Speculative GOTENT relaxation must be reverted reliably when layout places targets out of range or at odd addresses.

## Test/build signals

This file is included in the `lldELF` CMake source list. Useful tests cover s390x absolute/PC/GOT/GOTPLT relocations, PLT header emission, IFUNC/IPLT addends, GD/LD/IE/LE TLS transitions, `R_390_GOTENT` relaxation and fallback, and relocation overflow diagnostics.
