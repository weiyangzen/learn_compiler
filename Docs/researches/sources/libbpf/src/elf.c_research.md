# Research: sources/libbpf/src/elf.c

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/elf.c`
Purpose: ELF utility layer for opening ELF files and resolving symbol offsets for uprobes and other symbol-based attachment flows.

Important symbols/configuration:
- `elf_open()`/`elf_close()` wrap libelf setup and lifetime.
- `struct elf_sym_iter` plus `elf_sym_iter_new()`/`elf_sym_iter_next()` abstract iteration over `SHT_DYNSYM` or `SHT_SYMTAB`, optionally with GNU versioning metadata (`SHT_GNU_versym`, `SHT_GNU_verdef`).
- `elf_find_func_offset()` resolves one function symbol, handling versioned names (`foo@VER`, `foo@@VER`) and weak/non-weak ambiguity.
- `elf_resolve_syms_offsets()` resolves a fixed list of symbols efficiently via sorted lookup.
- `elf_resolve_pattern_offsets()` resolves all function offsets matching a glob.

Dependencies:
- Depends on `libelf`/`gelf` and libbpf internal helpers like `glob_match`, `libbpf_ensure_mem`, and logging.
- Uses section-header address/offset translation to convert symbol VAs into file offsets expected by uprobe APIs.

Integration role:
- Backend for libbpf features that need robust symbol lookup in executables/shared libraries, especially uprobe and USDT attachment.

Risks:
- Symbol ambiguity handling prefers one non-weak definition; binaries with multiple real matches error out.
- Version handling differs for dynsym vs symtab; callers must pass the right symbol spelling if they care about specific versions.
- Offset `0` is treated as invalid in practice, which is correct for shared-library probing semantics but worth remembering for odd binaries.

Study notes:
- The critical helper is `elf_sym_offset()`: it explains why raw `st_value` is not enough for uprobes.
- Search order differs by API: single lookup prefers `DYNSYM` first; pattern lookup prefers `SYMTAB` first to avoid duplicates once something is found.
