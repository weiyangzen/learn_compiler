# Research: sources/libunwind/src/ia64/Gfind_unwind_table.c

## Purpose
- This file discovers IA-64 unwind-table metadata inside an ELF image and materializes it into libunwind's dynamic-info cache format.
- Its main job is to translate ELF program-header layout into a `UNW_INFO_FORMAT_TABLE` record that later table-search code can consume.

## Important APIs/Data Structures
- The primary entry point is `ia64_find_unwind_table(struct elf_dyn_info *edi, unw_addr_space_t as, char *path, unw_word_t segbase, unw_word_t mapoff, unw_word_t ip)`.
- The internal helper `find_gp()` derives the global-pointer value either from `PT_DYNAMIC` / `DT_PLTGOT` or by scanning the `.opd` section for function descriptors.
- The important structure output is `edi->di_cache`, especially `start_ip`, `end_ip`, `gp`, `format`, `u.ti.segbase`, `u.ti.table_len`, and `u.ti.table_data`.

## Control Flow
- The function first validates the ELF image, then scans program headers to locate the load segment corresponding to `mapoff`, the `PT_IA_64_UNWIND` segment, and optionally the dynamic segment.
- If both text and unwind segments are present, it computes the module IP range, resolves the GP value, tags the cache as `UNW_INFO_FORMAT_TABLE`, and points `table_data` at the mapped unwind table within the image.
- If the necessary segments are absent it returns `0`, distinguishing 'no unwind table found' from hard failures such as invalid ELF objects.

## Dependencies
- The file depends on ELF64 definitions, `libunwind_i.h`, and `elf64.h` helpers such as `_Uelf64_valid_object()` and the `elf_dyn_info` layout.
- It assumes IA-64 ELF conventions, especially `PT_IA_64_UNWIND`, `DT_PLTGOT`, and optional `.opd` function-descriptor sections.

## Integration Points
- This discovery routine feeds the later IA-64 table search in `Gtables.c` by preparing the `unw_dyn_info_t` cache record that search expects.
- It is used when libunwind loads unwind metadata from on-disk or mapped ELF objects rather than only from the current process's already-enumerated module list.

## Risks
- The fallback `.opd` probing logic assumes a conventional non-empty descriptor table; unusual or malformed binaries can still look structurally valid but produce the wrong GP value.
- Because the function builds pointers into the mapped image, any lifetime mismatch between `edi->ei.image` and downstream consumers would invalidate the cached table data.

## Test/Build Signals
- Useful build signals are successful compilation against ELF64 headers and the presence of IA-64-specific segment constants.
- A runtime success signal is a populated `edi->di_cache` with a nonzero table length and plausible GP value for binaries that advertise `PT_IA_64_UNWIND`.
