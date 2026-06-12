# Research: sources/linux/tools/objtool/orc_dump.c

## Purpose
Implements ORC unwind table dumping from an ELF file, printing instruction locations and decoded ORC entries.

## Important APIs/Data Structures
- Reads `.symtab`, `.strtab`, `.orc_unwind`, `.orc_unwind_ip`, and optional `.rela.orc_unwind_ip` sections.
- Uses a minimal `struct elf dummy_elf` only to pass ELF header data into `orc_print_dump()`.
- Main entry is `orc_dump(const char *filename)`.

## Control Flow
The function opens the file with libelf, scans sections for ORC and symbol data, validates ORC entry size, then iterates entries. If relocations exist, it resolves the referenced symbol or section name and addend; otherwise it computes addresses from `.orc_unwind_ip`. It then calls `orc_print_dump()` for each entry.

## Dependencies
Depends on libelf/GElf, objtool ORC and warning APIs, and architecture ORC type definitions.

## Integration Points
Called by objtool's ORC dump command. Complements `orc_gen.c`, which creates the sections being dumped.

## Risks
Assumes relocation count aligns with ORC entry count when `.rela.orc_unwind_ip` exists. Missing ORC sections cause a quiet no-op return, which is useful but can mask unexpected build omissions.

## Test/Build Signals
Valid ORC-enabled objects should print one line per ORC entry. Errors include bad `.orc_unwind` size and libelf failures while resolving section/symbol names.
