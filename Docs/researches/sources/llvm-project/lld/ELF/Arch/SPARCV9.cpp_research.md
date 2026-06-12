# Research: sources/llvm-project/lld/ELF/Arch/SPARCV9.cpp

## Purpose

This file implements lld ELF target support for 64-bit SPARC V9. It provides the SPARC relocation expression mapping, relocation writer, PLT entry writer, and target registration needed by the generic ELF linker pipeline.

## Important APIs/data structures

The only target class is anonymous `SPARCV9 final : public TargetInfo`. It overrides `getRelExpr`, `writePlt`, and `relocate`. The constructor initializes SPARC dynamic relocation kinds (`R_SPARC_COPY`, `R_SPARC_GLOB_DAT`, `R_SPARC_JMP_SLOT`, `R_SPARC_RELATIVE`, `R_SPARC_64`), PLT sizing, and default page/image parameters.

The relocation writer uses big-endian helpers such as `write32be`, `write64be`, and `read32be`. It supports absolute, PC-relative, GOT, PLT, 44-bit split, high/middle/low split, and local-exec TLS relocation encodings.

## Control flow

When the target is selected, the constructor sets ABI-specific constants such as 32-byte PLT entries, a four-entry PLT header, 8 KiB common pages, 1 MiB max pages, and a 1 MiB default image base.

`getRelExpr` maps relocation numbers into the generic linker expressions consumed by the rest of lld. Absolute forms return `R_ABS`, PC-relative forms return `R_PC`, GOT offsets return `R_GOT_OFF`, `R_SPARC_WPLT30` returns `R_PLT_PC`, local-exec TLS returns `R_TPREL`, and unknown relocations produce diagnostics with source location information.

`relocate` writes the final relocated value into the instruction or data field. It masks and shifts SPARC fields such as 30-bit word displacements, 22-bit immediates, 10-bit low fields, 44-bit split immediates, and TLS HIX/LOX encodings. Range checks are done with `checkUInt` or `checkInt` before updating instruction bits.

`writePlt` emits the fixed 32-byte PLT entry template and then applies local relocations to encode the PLT-entry offset and branch back to the PLT header sequence.

## Dependencies

The file includes `Symbols.h`, `SyntheticSections.h`, and `Target.h`, plus LLVM endian helpers. It relies on `ctx.in.plt` during PLT emission and on generic target/relocation checking helpers supplied by lld’s ELF backend.

## Integration points

`elf::setSPARCV9TargetInfo` installs this backend into `Ctx::target`. The generic relocation scanner uses `getRelExpr`, while the writer calls `relocate` and `writePlt` through `TargetInfo`. Dynamic symbol/relocation sections use the relocation type constants initialized in the constructor.

## Risks

The main risk is incorrect bitfield placement for SPARC instruction immediates, especially split-address forms and word-displacement branch encodings. Big-endian writes must remain consistent with SPARC ELF expectations. PLT entry offsets depend on the fixed PLT-header contract and can break lazy binding if the template or offset math changes without matching ABI tests.

## Test/build signals

This file is compiled into `lldELF` by the ELF CMake target. Good validation signals include SPARCV9 relocation tests, PLT/lazy-binding tests, TLS local-exec relocation tests, range-overflow diagnostics, and `llvm-readelf`/`llvm-objdump` checks for big-endian field encodings.
