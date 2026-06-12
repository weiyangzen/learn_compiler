# Research: sources/linux/tools/perf/util/symbol-elf.c

## Purpose
Provides the full libelf-backed symbol source implementation for perf. It reads ELF metadata, build IDs, debug links, symbol tables, dynamic symbols, PLT entries, kcore excerpts, and SDT notes, and maps ELF symbol addresses into perf DSO/map coordinate space.

## Important APIs/data structures
Exports `elf_section_by_name`, `filename__has_section`, `filename__read_build_id`, `sysfs__read_build_id`, `filename__read_debuglink`, `symsrc__init`, `symsrc__destroy`, `symsrc__has_symtab`, `symsrc__possibly_runtime`, `dso__load_sym`, `dso__synthesize_plt_symbols`, `file__read_maps`, `dso__type_fd`, `kcore_copy`, `kcore_extract__create`, `kcore_extract__delete`, SDT note helpers, and `symbol__elf_init`.

Key internal structures include `rel_info` for `.rel[a].plt`, `rela_dyn_info` for `.plt.got` naming, `kcore`, `phdr_data`, `sym_data`, and `kcore_copy_info`. `struct symsrc` stores the open fd, `Elf *`, ELF header, symbol/dynamic/opd sections, and address-adjustment flags.

## Control flow
`symsrc__init` opens or decompresses a DSO, initializes libelf, optionally unwraps `.gnu_debugdata`, validates build IDs, discovers `.symtab`, `.dynsym`, and `.opd`, and marks whether symbols need address adjustment. `dso__load_sym` records DSO metadata, deletes stale module kallsyms if needed, then loads `.symtab`, `.dynsym`, and sometimes runtime dynsym data through `dso__load_sym_internal`.

`dso__load_sym_internal` walks ELF symbols, filters functions/objects/labels, rejects architecture mapping symbols, handles PPC64 OPD entries, adjusts user or kernel addresses, creates section-specific kernel maps when required, demangles names, inserts `struct symbol` objects, and fixes symbol ends/duplicates. PLT synthesis scans `.plt`, `.plt.got`, `.plt.sec`, and relocation sections to create `@plt` symbols. kcore helpers read/copy program headers and bytes to create compact kernel code snapshots.

## Dependencies
Depends on libelf/gelf, Linux ELF constants, perf DSO/map/machine/debug/compress/copyfile helpers, kallsyms parsing, BFD optional helpers, LZMA decompression, vdso handling, and standard file APIs. SDT parsing additionally depends on `gelf_getnote` when available.

## Integration points
This file is selected when `HAVE_LIBELF_SUPPORT` is enabled and backs the declarations in `symbol.h` and `symsrc.h`. `symbol.c` calls it through `symsrc__init`, `dso__load_sym`, `dso__synthesize_plt_symbols`, `file__read_maps`, build-id readers, and kcore helpers. It also feeds map creation for kernel sections and module DSOs.

## Risks
Address translation is architecture-sensitive and easy to regress, especially for ET_REL kernels/modules, PPC64 OPD, ARM/ARM64/RISC-V mapping symbols, IFUNC PLT entries, and kcore remaps. Build-ID validation can reject otherwise readable symbol files unless `ignore_vmlinux_buildid` is set. The file contains duplicated lines in a few places, but they are mostly harmless; they still signal merge or copy-paste risk. Temporary `.gnu_debugdata` and kcore extraction paths require careful cleanup on failures.

## Test/build signals
Build requires libelf and the configured optional helpers. Useful tests include build-id reading from normal/compressed files, debuglink reading, stripped vmlinux fallback, module symbol loading, PLT synthesis on x86 and non-x86, kcore copy/extract with kallsyms/modules, SDT note parsing, and cross-architecture ELF fixture coverage.
