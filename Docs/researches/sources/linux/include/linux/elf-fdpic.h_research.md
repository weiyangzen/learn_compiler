# Research: sources/linux/include/linux/elf-fdpic.h

## Purpose
Defines kernel-side FDPIC ELF loader parameter state and maps generic ELF FDPIC names to 32-bit or 64-bit UAPI layouts depending on `ELF_CLASS`.

## Important APIs/Data Structures
`struct elf_fdpic_params` records a copied ELF header, program headers, user-visible load map, mapped addresses for headers, program headers, load map, entry, stack size, dynamic section, load address, and flags. Flags describe segment arrangement, stack executability, executable identity, and object presence.

## Control Flow
FDPIC binary loading fills `elf_fdpic_params` for the executable and interpreter, computes/load maps segments according to arrangement flags, and may call `elf_fdpic_arch_lay_out_mm()` on MMU systems for architecture-specific address placement.

## Dependencies
Includes `uapi/linux/elf-fdpic.h` and relies on the generic ELF aliases provided by `linux/elf.h`/architecture ELF definitions.

## Integration Points
Used by FDPIC binfmt support and architecture memory-layout code for systems where ELF text/data can be independently relocated.

## Risks
The 32/64-bit aliasing must match `ELF_CLASS`. Incorrect arrangement flags can violate `PT_LOAD` virtual-address requirements or produce incompatible user load maps.

## Test/Build Signals
Signals include FDPIC-enabled architecture builds, MMU and NOMMU loader tests, interpreter plus executable load-map validation, and stack permission checks from `PT_GNU_STACK`.
