# Research: sources/linux/lib/buildid.c

## Purpose
`buildid.c` parses GNU build IDs from ELF note segments in files, VMAs, raw buffers, and the running kernel's note section.

## Important APIs and Data Structures
- Public APIs: `build_id_parse_nofault()`, `build_id_parse()`, `build_id_parse_file()`, `build_id_parse_buf()`, and optionally `init_vmlinux_build_id()`.
- File reader helpers: `freader_init_from_file()`, `freader_init_from_mem()`, `freader_fetch()`, and `freader_cleanup()`.
- Main parser targets: ELF headers, program headers, and `Elf32_Nhdr` note entries.
- Global output under selected configs: `vmlinux_build_id`.

## Control Flow
The file reader abstracts file-backed and memory-backed reads. In nofault mode it uses page-cache folio lookup and local kmap; in faultable mode it uses `__kernel_read()`. ELF parsing validates magic and type, chooses 32-bit or 64-bit program-header traversal, scans up to `MAX_PHDR_CNT` PT_NOTE segments, and extracts a GNU `NT_GNU_BUILD_ID` note into the caller buffer.

## Dependencies
The file depends on ELF definitions, file/page-cache APIs, folios, secretmem detection, overflow helpers, and build ID constants from `linux/buildid.h`.

## Integration Points
Stacktrace build-id support, vmcore info, perf/BPF-style symbolization, and VMA/file consumers can use these helpers to identify executable mappings. `init_vmlinux_build_id()` reads linker note symbols for the running kernel.

## Risks
- Nofault parsing fails unless needed file folios are already cached and uptodate.
- Secretmem mappings are explicitly rejected.
- Parser support is limited to executable and shared-object ELF files and clamps program headers to `MAX_PHDR_CNT`.
- Endianness is not normalized in this file; it assumes native-readable ELF fields for its target use.
- Pointer returns from `freader_fetch()` can be invalidated by subsequent fetches, so the code must copy fields before fetching again.

## Test/Build Signals
- Tests should cover file, VMA, nofault, and raw note-buffer paths.
- ELF fixtures should include 32-bit/64-bit, missing notes, malformed note sizes, oversized build IDs, many program headers, non-ELF files, and non-EXEC/DYN types.
- Build with `CONFIG_STACKTRACE_BUILD_ID` or `CONFIG_VMCORE_INFO` to exercise `vmlinux_build_id`.
