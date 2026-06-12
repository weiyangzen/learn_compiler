# Research: sources/llvm-project/lld/MachO/Relocations.h

## Purpose
`Relocations.h` defines the compact Mach-O relocation data model, relocation-attribute bitmask, validation/reporting APIs, range-check helpers, and low-level address writing utilities used by target-specific relocation application.

## Important APIs/Data Structures
- `RelocAttrBits` is a bitmask enum describing relocation properties: byte width, PC-relative, absolute, external/local symbol support, paired addend/subtractor forms, branch, GOT, TLV, relaxable load, pointer load, unsigned, and invalid.
- `RelocAttrs` pairs a target relocation name with its attribute bits and provides `hasAttr()`.
- `Relocation` stores type, PC-relative flag, Mach-O length encoding, subsection-relative offset, addend, and a `PointerUnion<Symbol *, InputSection *>` referent.
- `SymbolDiagnostic` carries a symbol and reason for non-relocation-specific range diagnostics.
- `checkInt()` and `checkUInt()` validate encoded signed/unsigned ranges and dispatch to `reportRangeError()`.
- `writeAddress()` writes 32-bit or 64-bit little-endian addresses according to Mach-O `r_length` values 2 or 3.

## Control Flow
Relocations are parsed into `Relocation` records, then target and section code inspect attribute metadata, validate symbol compatibility, compute target values, range-check them with `checkInt()` or `checkUInt()`, and finally write addresses or instruction fields.

## Dependencies
- Uses LLVM bitmask enum support, `PointerUnion`, Mach-O constants, and endian helpers.
- Forward-declares `Symbol` and `InputSection` to keep the relocation record small and decoupled.
- The target layer supplies concrete `RelocAttrs` through `target->getRelocAttrs()` in implementation code.

## Integration Points
- `InputSection` stores relocation vectors and uses this structure during scanning and writing.
- Target-specific architecture code consumes relocation attributes and range helpers.
- Synthetic sections use relocation helpers when interpreting metadata references, especially cstrings and Objective-C method lists.
- Error-reporting integration allows relocation failures to map back to input sections through implementation code.

## Risks
- `length` uses Mach-O encoding rather than raw byte count; helpers assume length 2 means 4 bytes and length 3 means 8 bytes.
- `PointerUnion` keeps the record compact but requires callers to know whether a relocation can refer to a symbol or section.
- Range helpers depend on correct bit counts; an architecture writer passing the wrong width can mask real overflow bugs.
- The header comment namespace terminator says `lld::Macho`, but the actual namespace is `lld::macho`; it is only a comment but can confuse readers.

## Test/Build Signals
- Static size checks in the implementation catch accidental growth of `Relocation` on 64-bit platforms.
- Architecture relocation tests should cover every relocation type's attribute matrix and range limits.
- Tests for 32-bit and 64-bit pointer relocations should verify `writeAddress()` behavior through final binary bytes.
