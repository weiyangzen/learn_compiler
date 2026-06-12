# Research: sources/linux/scripts/elf-parse.h

## Purpose
`elf-parse.h` defines ELF32/ELF64 union types, the `elf_funcs` accessor table, endian-aware inline readers/writers, and convenience wrappers for section headers, symbols, and RELA entries. It lets host tools use one API after `elf_map()` has selected class/endian behavior.

## Important APIs/data structures
- `Elf_Ehdr`, `Elf_Shdr`, `Elf_Sym`, and `Elf_Rela` unions overlay 32-bit and 64-bit ELF records.
- `struct elf_funcs` contains function pointers for ELF header, section, symbol, relocation, and endian access.
- Inline wrappers such as `ehdr_shoff()`, `shdr_size()`, `sym_value()`, and `rela_addend()` dispatch through `elf_parser`.
- `rbe/rle/r2be/r2le/r8be/r8le` and `wbe/wle/w8be/w8le` perform unaligned endian conversion.

## Control flow
The header has inline dispatch flow only. After `elf-parse.c` initializes `elf_parser`, each wrapper calls the active function pointer or endian helper for the mapped file's class and byte order.

## Dependencies
It includes `<elf.h>` and kernel tools byte-shift headers. It depends on `elf_parser` being initialized by `elf_map()` before wrapper use.

## Integration points
Host tools include this header to traverse mapped ELF files without duplicating 32/64-bit and endian conditionals. `rela_write_addend` supports tools that patch relocation addends.

## Risks
Calling accessors before successful `elf_map()` leaves function pointers unset. The header defines `SHDR_WORD` twice with identical content, which is harmless but brittle. Inline casts for RELA addends rely on expected ELF layout and unaligned access helpers.

## Test/build signals
Signals include clean host compilation against current kernel tools headers, correct values from section/symbol/relocation wrappers on known ELF fixtures, and successful writeback through relocation addend writers.
