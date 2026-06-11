# Research: sources/libabigail/include/abg-elf-based-reader.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-elf-based-reader.h`
- Purpose: common abstract base for readers that consume ELF plus richer debug formats such as DWARF or CTF.
- Important symbols:
  - `class elf_based_reader : public elf::reader`
  - Overloads of `initialize(...)`
  - `read_and_add_corpus_to_group(...)`
  - pure virtual `initialize(..., bool load_all_types, bool linux_kernel_mode)`
- Dependencies: `abg-elf-reader.h`, `abg-corpus.h`, STL memory/string.
- Integration role: layering point between raw ELF access (`elf::reader`) and format-specific debug readers; shared object for corpus-group workflows.
- Risks:
  - Uses raw `priv*` pimpl rather than smart pointer; destructor correctness matters.
  - Multiple `initialize` overloads can obscure which path a subclass must honor.
- Study notes: this file is mostly interface glue; concrete behavior will live in DWARF/CTF implementations.
