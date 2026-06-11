# Research: sources/llvm-project/llvm/include/llvm/Object/ELFTypes.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/ELFTypes.h`
- Purpose: declares ELF ABI layout types specialized by endianness and 32/64-bit width, plus helper methods for symbol/relocation/note/hash/version/compression records.
- Important symbols: `ELFType<E, Is64>` is the core type family; macro `LLVM_ELF_IMPORT_TYPES_ELFT` imports all nested aliases into templates; `Elf_Sym_Impl` adds symbol binding/type/visibility helpers; `Elf_Rel_Impl` handles both REL/RELA and MIPS64 little-endian `r_info` quirks; `Elf_Nhdr_Impl`/`Elf_Note_Impl`/`Elf_Note_Iterator_Impl` encapsulate note layout/iteration.
- Dependencies: `BinaryFormat/ELF.h`, `BBAddrMap.h`, `Endian`, `MathExtras`, `Error`.
- Integration role: all ELF parsers/wrappers depend on these packed storage views instead of duplicating raw ABI structs.
- Risks: these are storage-layout types with packed endian fields, so accidental copies/conversions can hide endian semantics; note iteration relies on external error storage and overflow detection; macros simplify code but obscure actual imported names and can complicate refactoring.
- Study notes: this file is the ABI vocabulary. Reading `ELF.h` and `ELFObjectFile.h` is much easier once the `ELFT` alias set and per-struct helpers are familiar.
