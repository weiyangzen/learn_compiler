# Research: sources/libabigail/tools/abidw.cc

Source group: `group-004749-e8c7b494f41c`
Grouped report: `Docs/researches/groups/group-004749-e8c7b494f41c_research.md`

## `sources/libabigail/tools/abidw.cc`
- Purpose: reads an ELF/archive or Linux kernel tree, builds a libabigail corpus or corpus group, and serializes it to native ABIXML. It can also round-trip the result through ABIXML and compare it back to itself (`--abidiff`).
- Important symbols/config: `options` drives serialization knobs such as `write_architecture`, `write_comp_dir`, `write_parameter_names`, `type_id_style`, `load_all_types`, and dependency/group-building flags. `perform_self_comparison` is the round-trip validator. `load_corpus_and_write_abixml` handles regular files; `load_kernel_corpus_group_and_write_abixml` handles kernel distro directories.
- Dependencies: uses `create_best_elf_based_reader` for DWARF/CTF/BTF ingestion, `xml_writer` APIs for output, `abixml::create_reader` for round-trip validation, and tools-utils helpers for dependency expansion and kernel corpus-group assembly.
- Integration role: this is the main producer of ABIXML from binaries, and its self-diff mode acts as a serializer/deserializer consistency check for libabigail.
- Risks: `--abixml-version` and `--version` both claim `-v`; the first branch makes ABIXML version’s short form effectively unreachable. Help parsing accepts `--h` but not `-h` even though usage advertises `-h`. `--add-binaries` repeats the same comma-detection bug as `abidiff`. The usage text duplicates `--follow-dependencies`.
- Study notes: suppression handling is richer than simple filtering: `--force-early-suppression` and header-derived suppressions can drop IR nodes before writing, which changes emitted ABIXML shape rather than only hiding report output.
