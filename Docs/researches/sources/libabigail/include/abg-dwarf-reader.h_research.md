# Research: sources/libabigail/include/abg-dwarf-reader.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-dwarf-reader.h`
- Purpose: declares DWARF-specific entry points for building `corpus` objects and symbol lookups from ELF files containing DWARF debug info.
- Important symbols:
  - `create_reader`, `reset_reader`: lifecycle for `elf_based_reader`.
  - `read_corpus_from_elf`: main deserialization entry point with `fe_iface::status`.
  - `lookup_symbol_from_elf`, `lookup_public_function_symbol_from_elf`: symbol query helpers.
- Dependencies: `libdwfl` via `<elfutils/libdwfl.h>`, `abg-corpus.h`, `abg-suppression.h`, `abg-elf-based-reader.h`.
- Integration role: DWARF frontend on top of the generic ELF reader stack; bridges binary/debug-info parsing into libabigail IR.
- Risks:
  - API exposes multiple booleans (`read_all_types`, `linux_kernel_mode`, `demangle`) that affect behavior but are not strongly typed.
  - Status propagation is externalized; callers must inspect `fe_iface::status`.
- Study notes: pair this with `abg-elf-based-reader.h` and `abg-fe-iface.h` to understand construction flow and frontend options.
