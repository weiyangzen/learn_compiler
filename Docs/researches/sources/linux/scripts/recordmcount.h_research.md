# Research: sources/linux/scripts/recordmcount.h

## Purpose
`recordmcount.h` is included twice by `recordmcount.c` to generate parallel 32-bit and 64-bit ELF implementations without duplicating the algorithm. It provides the core scan, relocation synthesis, and section-appending logic for `__mcount_loc`.

## Important APIs/Data Structures
The header maps generic names such as `append_func`, `sift_rel_mcount`, `nop_mcount`, `find_secsym_ndx`, `has_rel_mcount`, `tot_relsize`, and `do_func` onto `append32`/`append64`-style functions based on `RECORD_MCOUNT_64`. It also maps `Elf_*` types, relocation helpers, integer width, alignment, and address entry size. Important mutable hooks are `is_fake_mcount`, `Elf_r_sym`, `Elf_r_info`, and `mcount_adjust`.

## Control Flow
`do_func()` locates section headers, string tables, symbol tables, and relocation sections. It computes total relevant relocation size, allocates output arrays, finds a base symbol per text section, calls `sift_rel_mcount()` to extract call-site offsets, optionally calls `nop_mcount()` for ignored sections, and finally calls `append_func()` to append the new string table, section table, `__mcount_loc`, and relocation entries.

## Dependencies
This header depends on globals and helpers from `recordmcount.c`, including endian wrappers, `uwrite()`, `ulseek()`, allocation, section-name policy, architecture callbacks, and relocation type values.

## Integration Points
Its generated `do32()` and `do64()` are the main workhorses behind `recordmcount.c`. The logic feeds ftrace, the final linker, and module loader by producing relocatable `__mcount_loc` entries.

## Risks
Because this is macro-expanded C, naming collisions and state leakage between 32-bit and 64-bit inclusions are easy to introduce. Incorrect extended section index handling, weak-symbol selection, or addend calculation can create unusable trace tables. The append strategy intentionally leaves old ELF tables as ignored garbage.

## Test/Build Signals
Build success across 32-bit and 64-bit targets is the primary signal. Inspecting generated objects should show appended `__mcount_loc`/`.rel[a]__mcount_loc` and no duplicate section when rerun.
