# Research: sources/linux/arch/s390/tools/relocs.c

## Purpose
Implements a host-side ELF relocation scanner for s390 that reads an executable image, extracts
relocation offsets of interest, and emits them in a compact sorted form.

## Important APIs/Data Structures
Important types are `struct relocs` and `struct section`, along with the global ELF header fields
`ehdr`, `shnum`, and `shstrndx`. The main routines are `read_ehdr()`, `read_shdrs()`,
`read_relocs()`, `do_reloc()`, `walk_relocs()`, `sort_relocs()`, `emit_relocs()`, `process()`, and
`main()`.

## Control Flow
The program reads and validates the ELF header, normalizes endianness, loads section headers and
relocation tables, walks each relocation entry to decide whether its offset should be kept,
accumulates offsets in a growable array, sorts them, and prints them. The code treats 64-bit big-
endian s390 ELF as the expected input model and exits fatally on structural mismatches.

## Dependencies
Depends on host libc, ELF definitions, and the s390 relocation format assumptions embedded in the
macros at the top of the file. It is architecture-specific despite sharing the general pattern of
other kernel relocation scanners.

## Integration Points
Integration is build-time only: the `relocs` host program is produced by `arch/s390/tools/Makefile`
and then used by other build stages that need relocation metadata from s390 images. Its output helps
later tooling reason about places that must be fixed up.

## Risks
Risks include endian mistakes, unsupported ELF variants, and silent omission of relocation classes
if `do_reloc()` does not cover a new type. Because the tool uses fatal exits for most validation
failures, it is robust against malformed input but not forgiving.

## Test/Build Signals
Build signals are the host-program target and successful processing of a real s390 ELF image. There
are no unit tests in the file; correctness is inferred from valid output and downstream relocation
consumers behaving properly.
