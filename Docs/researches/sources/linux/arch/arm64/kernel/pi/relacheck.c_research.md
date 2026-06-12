# Research: sources/linux/arch/arm64/kernel/pi/relacheck.c

## Purpose
- Host-side ELF post-processing tool that rejects unexpected absolute relocations in arm64 position-independent early boot objects.
- Rewrites allowed `R_AARCH64_ABS64` relocations in `.rodata.prel64` sections into `R_AARCH64_PREL64`.

## Important APIs/Data Structures
- Global ELF mapping state: `ehdr`, `shdr`, `strtab`, and `swap`.
- `swab_elfxword()`, `swab_elfword()`, `swab_elfhword()`: endian-safe field readers for possibly foreign-endian ELF files.
- `main()`: opens, mmaps, scans section headers, rewrites relocation entries, and deletes the file on validation failure.

## Control Flow
- Parses arguments, opens the generated object, and mmaps it read-write.
- Iterates all section headers, selecting only `SHT_RELA` sections that relocate allocated data rather than executable text.
- For each `R_AARCH64_ABS64` relocation, either converts it to `PREL64` when the target section name contains `.rodata.prel64` or aborts with an error and removes the file.

## Dependencies
- Uses libc and POSIX APIs: `open`, `fstat`, `mmap`, `close`, `unlink`.
- Depends on ELF64 relocation definitions and AArch64 relocation numbers from `<elf.h>`.

## Integration Points
- Fits into the arm64 build pipeline for PI startup code as a guardrail against relocation types that early boot cannot safely tolerate.
- Enforces the contract established by `pi.h` PREL64 helpers.

## Risks
- The tool mutates build artifacts in place; incorrect section-name matching or relocation handling can silently damage objects.
- It only handles the specific relocation pattern this startup flow expects, so toolchain changes can break it.
- Failure path unlinks the output file, which is appropriate for build hygiene but disruptive if invoked on the wrong target.

## Test/Build Signals
- Main signal is process exit status plus the explicit `Unexpected absolute relocations detected` diagnostic.
- Successful builds imply all surviving ABS64 references were confined to `.rodata.prel64`.

