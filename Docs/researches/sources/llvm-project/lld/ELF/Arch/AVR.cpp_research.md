# Research: sources/llvm-project/lld/ELF/Arch/AVR.cpp

## Purpose
This file implements preliminary lld ELF target support for AVR microcontrollers. It provides relocation classification, relocation writing for AVR instruction encodings and data fields, thunk decisions for far program-memory accesses, and output e_flags merging.

## Important APIs and Data Structures
- `AVR : TargetInfo` is the target implementation. Its constructor enables thunks.
- `getRelExpr()` classifies AVR relocation types as absolute, PC-relative, or unknown.
- `needsThunk()` requests thunks for `R_AVR_LO8_LDI_GS` and `R_AVR_HI8_LDI_GS` when the symbol virtual address exceeds the 17-bit direct range.
- `relocate()` writes many AVR relocation formats, including 8/16/32-bit data, program-memory word addresses, LDI immediates, LDS/STS fields, port fields, PC-relative branches, small immediates, and 22-bit call fields.
- `writeLDI()` is a helper that inserts an 8-bit value into AVR LDI instruction bit positions.
- `calcEFlags()` merges AVR architecture flags and preserves `EF_AVR_LINKRELAX_PREPARED` only if all inputs have it.

## Control Flow
Target setup calls `setAVRTargetInfo()` and installs `AVR`.

Relocation scanning asks `getRelExpr()` for expression classification. Absolute relocations return `R_ABS`, 7-bit and 13-bit PC-relative relocations return `R_PC`, and unsupported types emit an error.

During relocation writing, `relocate()` switches by relocation type, performs width and alignment checks where required, and writes the relocation result into the appropriate instruction or data field. Program-memory relocations divide byte addresses by two because AVR code addresses are word-oriented for those instructions.

For e_flags, `calcEFlags()` starts from the first object, checks every other object for matching architecture bits, clears the link-relax-prepared flag unless every input has it, and returns the merged flags.

## Dependencies
The file depends on lld ELF `TargetInfo`, `InputFiles`, `Symbols`, `Thunks`, relocation helpers such as `checkUInt`, `checkInt`, and `checkAlignment`, LLVM AVR ELF constants, and little-endian accessors.

It assumes AVR object files are `ELF32LE` for e_flags extraction.

## Integration Points
- `setAVRTargetInfo()` registers the target.
- Thunk generation is enabled through `needsThunks = true` and the `needsThunk()` override.
- `calcEFlags()` integrates with final ELF header generation and incompatible-ISA diagnostics.
- Relocation expressions and writers plug into generic lld relocation scanning and application.

## Risks
- AVR instruction encodings are compact and non-contiguous. Incorrect masks or shifts can produce invalid instructions.
- Some relocations intentionally skip strict checks, such as `R_AVR_16` masking high bits for code/data space conventions; this can hide unexpected overflow if used incorrectly.
- Far-symbol thunk logic only covers GS LDI relocations in this file.
- The file comment states AVR support is preliminary, so behavioral coverage may be narrower than mature targets.

## Test/Build Signals
- Tests should cover each relocation family, especially LDI variants, PM relocations with alignment checks, branch offsets, CALL encoding, LDS/STS, port relocations, and thunk triggering above `0x20000`.
- e_flags tests should verify incompatible ISA diagnostics and link-relax flag clearing when any object lacks `EF_AVR_LINKRELAX_PREPARED`.
- Build signals are successful compilation with AVR relocation constants and link tests that inspect emitted instruction bytes.
