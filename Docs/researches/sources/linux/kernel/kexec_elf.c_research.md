# Research: sources/linux/kernel/kexec_elf.c

## Purpose
`kexec_elf.c` provides ELF image parsing and loading helpers for the `kexec_file_load` path. It reads ELF headers from an in-memory kernel buffer, handles ELF byte order conversion, validates executable/loadable segments, probes architecture compatibility, and adds PT_LOAD segments to a `struct kimage`.

## Important APIs and Data Structures
- Public helpers: `kexec_build_elf_info()`, `kexec_free_elf_info()`, `kexec_elf_probe()`, and `kexec_elf_load()`.
- Parser state: `struct elfhdr`, `struct elf_phdr`, and `struct kexec_elf_info`.
- Internal helpers convert fields with `elf16_to_cpu()`, `elf32_to_cpu()`, and `elf64_to_cpu()`.
- `kexec_elf_load()` fills a caller-provided `struct kexec_buf` and delegates placement to `kexec_add_buffer()`.

## Control Flow
`kexec_elf_probe()` calls `kexec_build_elf_info()`, then releases temporary program-header memory and checks `elf_check_arch()`. `kexec_build_elf_info()` calls `elf_read_from_buffer()`, requires an executable or dynamic ELF type, requires program headers, and rejects PT_INTERP.

`elf_read_from_buffer()` reads a normalized ELF header with `elf_read_ehdr()` and then reads program headers with `elf_read_phdrs()`. Header validation checks magic, class, byte order, version, entry sizes, and table bounds. Program-header validation checks file and physical-address overflow/truncation.

`kexec_elf_load()` walks PT_LOAD headers, points `kbuf->buffer` into the original ELF buffer, constrains file size to memory size, uses physical address and alignment hints from the program header, and records the lowest placed load address.

## Dependencies
The file depends on `<linux/elf.h>`, `<linux/kexec.h>`, allocation helpers, endian conversion helpers, and architecture-provided `elf_check_arch()`. Placement is delegated to `kexec_add_buffer()` from the file-mode kexec implementation.

## Integration Points
- Used by architecture-specific `struct kexec_file_ops` loaders that accept ELF vmlinux images.
- Produces `kexec_buf` inputs consumed by `kexec_file.c`.
- Shares ownership rules with `struct kexec_elf_info`: callers must call `kexec_free_elf_info()` after successful `kexec_build_elf_info()`.

## Risks
- The listed source contains an extra closing brace after `elf_read_phdr()` switch handling; if present literally, it is a compile blocker.
- ELF parsing trusts the already-read kernel buffer but must protect against overflow and truncated tables; missed validation would be a loader security issue.
- `kexec_elf_load()` uses `p_paddr` as a minimum placement hint rather than fixed placement, so architecture loaders must understand the relocation/placement expectations.

## Test/Build Signals
- Build with file-mode kexec and at least one ELF-based architecture loader enabled.
- Exercise little-endian and big-endian ELF images, invalid class/data/version, missing program headers, PT_INTERP rejection, truncated tables, and PT_LOAD placement.
- A compile pass should explicitly confirm the apparent brace mismatch in this subset.
