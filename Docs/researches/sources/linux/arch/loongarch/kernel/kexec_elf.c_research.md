# Research: sources/linux/arch/loongarch/kernel/kexec_elf.c

## Purpose
Loads ELF-format LoongArch kernels for `kexec_file_load`, mapping PT_LOAD segments and then attaching initrd/cmdline segments.

## Important APIs/Data Structures
Key types: `kimage`, `elfhdr`, `kexec_elf_info`, `kexec_buf`, `elf_phdr`, `kexec_segment`, `kexec_file_ops`. Key entry points: `_elf_kexec_load`, `elf_kexec_load`, `kexec_elf_ops`.

## Control Flow
`elf_kexec_load` builds parsed ELF metadata, prepares a shared `kexec_buf`, remembers the first kernel segment slot, and delegates PT_LOAD mapping to `_elf_kexec_load`. The helper walks every program header, skips non-`PT_LOAD` segments, derives file and memory sizes, feeds each segment to `kexec_add_buffer`, and returns the loaded base via `text_offset`. The caller then loads initrd/cmdline side segments and derives `image->start` from the first loaded segment plus the ELF entry-point offset. Important configuration context in-file is `CONFIG_RELOCATABLE`.

## Dependencies
Direct dependencies visible in this file include `linux/elf.h`, `linux/kexec.h`, `linux/slab.h`, `linux/types.h`, `linux/memblock.h`, `asm/setup.h`.

## Integration Points
Integration happens through the `kexec_file_ops` table used by the generic file-based kexec path and through shared ELF parsing helpers such as `kexec_build_elf_info` and `kexec_free_elf_info`.

## Risks
The PT_LOAD walk and address arithmetic must match ELF expectations exactly; mistakes can yield truncated segments, wrong alignment, or an incorrect relocated entry address for the crash kernel.

## Test/Build Signals
Useful signals are successful compile/link plus end-to-end `kexec_file_load` coverage with a LoongArch ELF kernel image, especially images with multiple loadable segments and non-trivial `p_align` / `p_memsz` combinations.
