# Research: sources/linux/include/uapi/linux/elf-em.h

## Purpose
This header defines Linux UAPI constants for ELF `e_machine` target architecture values.

## Important APIs/data structures
The file exports `EM_*` numeric constants for architectures including x86, x86-64, ARM, AArch64, PowerPC, S390, RISC-V, BPF, C-SKY, LoongArch, MIPS, SPARC, PARISC, SuperH, MicroBlaze, and legacy interim values. It includes historical aliases such as `EM_MIPS_RS3_LE` and `EM_MIPS_RS4_BE` sharing value 10, `EM_ALPHA` using an interim value, and old Cygnus values.

## Control flow
ELF readers compare an ELF header `e_machine` field against these constants to decide whether a binary, object, module, or core file is for a supported architecture.

## Dependencies
The header has no external includes. It is a pure macro definition file and complements `linux/elf.h`.

## Integration points
It integrates with ELF loaders, module tools, binfmt handlers, crash dump tools, and object file analyzers that need Linux-recognized machine IDs.

## Risks
Some values are historical, duplicate, or explicitly described as rejected by Linux for certain binary/module types. Consumers should not infer support from the mere presence of a macro. Numeric values must remain stable for ABI compatibility.

## Test/build signals
Build tests should include the header standalone and with `linux/elf.h`. Parser tests should map known ELF samples to expected `EM_*` values and cover legacy aliases without treating them as distinct wire values.
