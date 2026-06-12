# Research: sources/linux/arch/arm/vdso/vdsomunge.c

## Purpose
This host utility rewrites the linked ARM vDSO ELF header to clear the soft-float ABI flag when present, ensuring the vDSO remains callable from both soft-float and hard-float user-space binaries under ARM EABI rules.

## Important APIs/data structures
- `fail()` and `cleanup()`: error/reporting path with automatic removal of partial output on failure.
- Endian helpers `read_elf_word()`, `read_elf_half()`, `write_elf_word()`.
- ELF fields validated in `main()`:
  - `e_ident[EI_CLASS]`
  - `e_ident[EI_DATA]`
  - `e_type`
  - `e_machine`
  - `e_flags`
- ARM-specific constants:
  - `EF_ARM_EABI_VER5`
  - `EF_ARM_ABI_FLOAT_SOFT`
  - `EF_ARM_ABI_FLOAT_HARD`

## Control flow
- Parses input/output path arguments and registers `cleanup()` with `atexit`.
- Opens and `mmap`s the input ELF, validates the ELF magic, 32-bit class, shared-object type, ARM machine type, and EABI version.
- Rejects any image with `EF_ARM_ABI_FLOAT_HARD` set.
- Creates and maps the output file, copies the input bytes, and conditionally clears `EF_ARM_ABI_FLOAT_SOFT` in the output header.
- Calls `msync()` to commit the updated image and exits successfully.

## Dependencies
- Host C library and system interfaces: `open`, `fstat`, `mmap`, `ftruncate`, `msync`, `unlink`.
- ARM ELF flag definitions from `<elf.h>`, with local compatibility fallbacks for older headers.

## Integration points
- Built and executed by `arch/arm/vdso/Makefile` as the `vdsomunge` host tool.
- Operates on `vdso.so.raw` to produce `vdso.so.dbg`.

## Risks
- Strong assumptions: ELF32, `ET_DYN`, `EM_ARM`, and EABI v5 only. Toolchain changes outside those assumptions cause hard failure.
- The utility rewrites only `e_flags`; if future compatibility issues require deeper ELF changes, this tool would be insufficient.

## Test/build signals
- Successful execution leaves the output file intact and synced.
- Failure removes the partial output and prints a precise validation error.
- A useful validation signal is comparing the output ELF flags before and after munging.
