# Research: sources/linux/tools/lib/bpf/linker.c

## Purpose
`linker.c` implements libbpf's BPF static linker. It combines multiple relocatable BPF ELF object files, resolves or preserves extern/global symbols, merges sections, relocations, BTF, and BTF.ext metadata, deduplicates BTF, and writes a final relocatable BPF ELF object.

## Important APIs/Data Structures
- Public API implementations: `bpf_linker__new`, `bpf_linker__new_fd`, `bpf_linker__add_file`, `bpf_linker__add_fd`, `bpf_linker__add_buf`, `bpf_linker__finalize`, and `bpf_linker__free`.
- `struct src_sec` tracks an input section, destination mapping, output offset, skip/ephemeral state, ELF handles, and BTF DATASEC type ID.
- `struct src_obj` tracks one input object, its ELF handles, section list, BTF/BTF.ext handles, symbol map, and BTF type map.
- `struct dst_sec` tracks an output section, ELF handles, raw data, section symbol index, BTF DATASEC variable info, and accumulated BTF.ext records.
- `struct glob_sym` tracks non-local symbols across inputs, including symbol index, section, string offset, BTF ID, extern/weak state, underlying type, and DATASEC variable index.
- `struct bpf_linker` owns the output FD/ELF, byte order, destination sections, string table, symbol table, BTF/BTF.ext, global symbols, and FD ownership.

## Control Flow
Construction creates or reuses an output FD, initializes an ELF writer, emits initial `.strtab` and `.symtab` sections, creates empty output BTF, and adds the required all-zero symbol. Adding an input file loads the ELF with libelf, fixes output endianness from the first input, validates ELF sections/symbols/relocations, validates BTF and BTF.ext references, fixes BTF DATASEC sizes and variable offsets, appends section data, appends/remaps symbols, appends/remaps relocations, appends/remaps BTF types and DATASEC variable info, and appends/remaps BTF.ext func/line/CO-RE records. Finalization adds consolidated DATASEC BTF types, materializes BTF.ext data, deduplicates BTF, sets BTF endianness, emits `.BTF` and optional `.BTF.ext`, finalizes string and raw section data, restores target byte order for executable sections if needed, and writes the ELF.

## Dependencies
The file depends on libelf, Linux ELF/BTF/BPF UAPI headers, mmap/fcntl/unistd APIs, public `libbpf.h`, `btf.h`, `libbpf_internal.h`, and `strset.h`. It uses internal helpers for BTF traversal, BTF map definition parsing, BPF instruction byte swapping, memory growth, memfd creation, error handling, and logging.

## Integration Points
The API is declared in `libbpf.h` and is intended for tools that need to link BPF object files before final loading. It integrates with BTF deduplication and raw-data emission from the BTF implementation, map definition parsing from internal libbpf map support, and public object-loading flows that later consume the final ELF. `bpf_linker__add_buf` bridges memory buffers into the same file-based path through `memfd_create`.

## Risks
The linker is format-sensitive and rejects many malformed or unsupported ELF shapes. Endianness conversion is subtle: instructions are converted to host order while merging and restored to target order before output. Global symbol resolution must correctly handle strong/weak definitions, externs, visibility, BTF type compatibility, `.maps` definitions, and DATASEC membership. Section deduplication for `license` and `version` requires identical contents. Relocation remapping is sensitive for calls against `STT_SECTION` in executable sections. BTF and BTF.ext record-size mismatches, missing string/type remaps, or unresolved externs can corrupt final debug/CO-RE metadata.

## Test/Build Signals
Build signals include libelf availability and successful compilation against current BTF/BPF UAPI definitions. Runtime tests should cover linking multiple objects with same and different endianness, duplicate license/version sections, weak/strong/global/extern symbol resolution, map definition compatibility, relocation remapping for calls and data, `.BTF`/`.BTF.ext` preservation, CO-RE relocation remapping, malformed ELF rejection, buffer-based linking through memfd, and final output loadability through libbpf.
