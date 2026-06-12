# Research: sources/linux/arch/mips/boot/elf2ecoff.c

## Purpose
Host-side utility that converts a MIPS ELF image into ECOFF format for firmware environments that expect ECOFF kernels.

## Important APIs/Data Structures
- Key functions: `copy()`, `combine()`, `phcmp()`, `convert_elf_hdr()`, `convert_elf_phdrs()`, `convert_elf_shdrs()`, `convert_ecoff_filehdr()`, `convert_ecoff_aouthdr()`, `convert_ecoff_esecs()`, `main()`
- Data structures/types: `struct sect`, `struct filehdr`, `struct aouthdr`, `struct scnhdr`
- Notable macros/constants: `PT_MIPS_REGINFO`, `PT_MIPS_ABIFLAGS`, `swab16`, `swab32`, `ECOFF_SEGMENT_ALIGNMENT`, `ECOFF_ROUND`

## Control Flow
`main()` reads and validates ELF headers, endian-swaps headers when needed, sorts/combines relevant segments, writes ECOFF file and section headers, copies the payload, and pads the output so older boot PROMs do not read past the data section.

## Dependencies
- Headers: `<stdio.h>`, `<string.h>`, `<errno.h>`, `<sys/types.h>`, `<fcntl.h>`, `<unistd.h>`, `<elf.h>`, `<limits.h>`, `<netinet/in.h>`, `<stdlib.h>`, `<stdint.h>`, `<inttypes.h>`
- Representative call dependencies: `copy()` -> `lseek()`, `perror()`, `exit()`, `read()`, `fprintf()`, `strerror()`; `combine()` -> `fprintf()`, `exit()`; `convert_elf_hdr()` -> `swab16()`, `swab32()`

## Integration Points
Part of the MIPS boot build toolchain; it is coupled directly to `ecoff.h` and the top-level boot Makefile.

## Risks
- As host-tool code, it must handle malformed binaries carefully or it can emit unusable boot artifacts.

## Test/Build Signals
- Host-tool signal: the corresponding image-generation utility must build and run successfully on representative ELF inputs.
