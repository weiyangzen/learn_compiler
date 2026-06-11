# Research: sources/libabigail/src/abg-ctf-reader.cc

Source group: `group-004735-29d497b752a2`
Grouped report: `Docs/researches/groups/group-004735-29d497b752a2_research.md`

## `sources/libabigail/src/abg-ctf-reader.cc`
Purpose: reads ELF-contained CTF debug information and builds libabigail IR/corpus objects from it.

- Core abstraction is `ctf::reader`, derived from `elf_based_reader`.
  - Tracks a `ctf_archive_t*`, raw CTF/symtab/strtab section buffers, current translation unit, a CTF-type-to-IR cache, and a set of unknown CTF type IDs.
  - Defers canonicalization until all types are built via `canonicalize_all_types()`.
- Entry flow in `read_corpus(...)`:
  1. mark origin with `corpus::CTF_ORIGIN`,
  2. `slurp_elf_info(status)` to read ELF symbols and required sections,
  3. open CTF archive from kernel `vmlinux.ctfa` or in-file sections,
  4. `process_ctf_archive()` to iterate public symbols and attach function/variable decls,
  5. canonicalize types and sort corpus exports.
- Important type builders:
  - `process_ctf_base_type`
  - `process_ctf_typedef`
  - `process_ctf_function_type`
  - `process_ctf_struct_type`
  - `process_ctf_union_type`
  - `process_ctf_array_type`
  - `process_ctf_qualified_type`
  - `process_ctf_pointer_type`
  - `process_ctf_enum_type`
  - `process_ctf_forward_type`
- Important configuration/behavior points:
  - one synthetic translation unit is created for all CTF content, with language forced to `LANG_C`;
  - public ELF symbols drive what gets materialized;
  - kernel mode has special fallback to locate `vmlinux.ctfa`;
  - named types may be reused from a corpus group via `should_reuse_type_from_corpus_group()`.
- Dependencies: libctf API, ELF helpers, symbol-table reader, IR/private IR utilities, exported-decls builder, and tooling helpers for filesystem lookup/timing.
- Integration role: one frontend/backend reader implementation that populates a corpus from CTF instead of DWARF or ABIXML.
- Risks:
  - several failures are handled by silent skip/ignore, so type coverage can degrade without hard failure;
  - diagnostics are mixed between status flags and raw `fprintf/cerr`;
  - `reset()` clears only part of reader state; `types_map`, `unknown_types_set`, and section buffers are not cleared here in the visible code;
  - qualification stripping mutates array element qualification before canonicalization and assumes non-canonical types.
- Study notes: the key design pattern is “build/cache incomplete IR first, then canonicalize later” to handle recursive C types and cross-references safely.
