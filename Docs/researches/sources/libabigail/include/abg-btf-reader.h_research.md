# Research: sources/libabigail/include/abg-btf-reader.h

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/include/abg-btf-reader.h`
- Purpose: public declaration of the BTF front-end constructor for reading ABI information from ELF+BTF.
- Important symbols: `abigail::btf::create_reader(...) -> elf_based_reader_sptr`; parameters expose ELF path, split-debug search roots, shared `environment`, `load_all_types`, and `linux_kernel_mode`.
- Dependencies: `abg-elf-based-reader.h`, `environment`, standard `vector<string>`.
- Integration role: optional reader entry point enabled when BTF support is configured; fits the same front-end pattern as DWARF/CTF readers.
- Risks: interface comments emphasize environment lifetime requirements; kernel-mode export semantics are specialized and can affect corpus visibility.
- Study notes: this header is intentionally narrow: factory only, no reader implementation details.
