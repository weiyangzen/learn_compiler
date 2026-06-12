# Research: sources/linux/scripts/sorttable.c

## Purpose
`sorttable.c` post-processes `vmlinux` or similar ELF images to sort `__ex_table`, optionally sort ORC unwind tables, and optionally sort `__mcount_loc`.

## Important APIs/Data Structures
The file uses `elf-parse.h` accessors through `elf_parser`. Core state includes `compare_extable`, `extable_ent_size`, `long_size`, ORC globals under `UNWINDER_ORC_ENABLED`, and mcount state under `MCOUNT_SORT_ENABLED`. Important structures are `func_info` and `elf_mcount_loc`. Main helpers include `do_sort()`, `do_file()`, `sort_relative_table()`, `sort_relative_table_with_data()`, `sort_orctable()`, `sort_mcount_loc()`, and `parse_symbols()`.

## Control Flow
`main()` optionally parses an `nm` file with `-s`, maps each executable/shared ELF image, and calls `do_file()`. `do_file()` selects architecture-specific extable layout and long size, then `do_sort()` locates sections and symbols, starts ORC and mcount sorting threads when enabled, sorts exception table entries, clears `main_extable_sort_needed`, joins worker threads, and unmaps the file.

## Dependencies
It depends on POSIX APIs, pthreads, `elf-parse.h`, architecture ELF constants, optional `asm/orc_types.h`, and nm-style symbol files for mcount filtering.

## Integration Points
Kbuild runs this late in kernel image production so runtime lookup tables are sorted before boot. It interacts with exception handling, ORC unwinding, ftrace mcount metadata, and the `main_extable_sort_needed` kernel flag.

## Risks
It mutates mapped binary images in place. Architecture-specific relative table formats and relocation types must be correct. Thread failures are reported after sorting attempts, so error propagation paths need attention. The `malloc(long_size * size)` expression in mcount sorting is conservative but can allocate more than the table byte size.

## Test/Build Signals
Success exits zero and clears `main_extable_sort_needed`. Failures mention missing `__ex_table`, `.symtab`, `.strtab`, incomplete ORC/mcount tables, or unrecognized ELF class/machine.
