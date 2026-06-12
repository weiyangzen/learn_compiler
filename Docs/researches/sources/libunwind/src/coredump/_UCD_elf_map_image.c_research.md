# Research: sources/libunwind/src/coredump/_UCD_elf_map_image.c

## Purpose
Maps the ELF image corresponding to a faulting IP, either from the original backing file or directly out of the core image when no backing file is known.

## Important APIs/Data Structures
The internal worker `CD_elf_map_image()` populates `ui->edi.ei`. `_UCD_get_elf_image()` locates the `coredump_phdr_t` covering an IP and returns the mapped header on success.

## Control Flow
If a segment has no backing file, the code `mmap`s the core-file slice for `p_memsz`, then unmaps the zero-fill tail beyond `p_filesz` to preserve inaccessible holes. If a backing file exists, it maps that file via `ucd_file_map()`. In both cases it validates the resulting image with `elf_w(valid_object)` and clears the mapping on failure.

## Dependencies
Uses the coredump file table, `_UCD_internal.h`, `_UCD_lib.h`, and the generic ELF helpers instantiated through `elf_w(...)`.

## Integration Points
Used by `_UCD_find_proc_info()` and `_UCD_get_proc_name()` to obtain an ELF image suitable for unwind-table discovery and symbol lookup.

## Risks
Ownership is tricky because `ui->edi.ei.image` can point either to a file-table mapping or a direct core-file mapping. The validation failure path always uses `munmap`, which must remain compatible with how the image was obtained.

## Test/Build Signals
Good runtime coverage includes symbol lookup from executable segments with and without `NT_FILE` mappings, plus partially dumped segments whose `p_memsz` exceeds `p_filesz`.
