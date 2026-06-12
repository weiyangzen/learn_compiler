# Research: sources/linux/arch/alpha/boot/tools/objstrip.c

## Purpose
`objstrip.c` is a host-side conversion utility that strips ELF or ECOFF/a.out executable headers and emits a raw bootable image for Alpha firmware. It can also generate a primary SRM boot block header.

## Important APIs/data structures
- Command-line flags: `-v` verbose logging, `-b` block-size padding, `-p` primary boot block mode.
- ELF parsing via `struct elf64_hdr` and `struct elf64_phdr` when `__ELF__` is enabled.
- ECOFF/a.out parsing via `struct exec` and macros like `N_MAGIC`, `N_TXTOFF`.
- `BLOCK_SIZE` and the primary-boot-block `bb[64]` layout.
- `usage()` and `main()` implement the full tool.

## Control flow
`main()` parses flags, opens the input object and optional output file, and dispatches two modes. In primary mode, it rounds the input size to a 512-byte boundary, fills a 64-word boot block descriptor including the string banner, sector count, and checksum, writes it, prints the padded size, and exits. In normal strip mode, it reads the object header, detects ELF by magic or falls back to ECOFF, validates executable format assumptions, extracts the payload offset/file size/memory size, seeks to the payload, copies initialized text+data bytes to the output, and optionally zero-fills bss/alignment padding up to `mem_size` or the requested block boundary.

## Dependencies
- Host POSIX APIs for file/stat operations.
- Linux UAPI headers for Alpha-relevant ELF, ECOFF, a.out, and `BLOCK_SIZE` constants.
- Toolchain define `__ELF__` to enable ELF parsing.

## Integration points
- Converts linked Alpha boot executables into raw images consumed by SRM/secondary loaders.
- The `-p` mode produces metadata that `mkbb` or boot-install workflows can place into a device boot block.
- Assumes the linker produced OMAGIC/EFL executable layouts compatible with direct payload extraction.

## Risks
- The tool warns about multiple ELF program headers but still proceeds; malformed linker output could therefore produce a bad raw image.
- ECOFF handling depends on legacy file-format assumptions and exact header sizes.
- Like `mkbb.c`, the code is aimed at manual/tooling workflows and does limited structured error reporting.

## Test/build signals
- Successful build depends on Linux object-format headers being available on the host.
- Correctness is signaled by raw output size, zero-filled tail behavior, and successful boot of the generated image.
