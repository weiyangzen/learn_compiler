# Research: sources/linux/arch/powerpc/include/asm/elf.h

## Purpose
Defines PowerPC ELF loading, core-dump register export, hwcap exposure, auxiliary-vector population, and ABI/personality rules.

## Important APIs/data structures
Key items are `elf_check_arch`, `ELF_ET_DYN_BASE`, `ELF_CORE_EFLAGS`, `PPC_ELF_CORE_COPY_REGS`, `ELF_HWCAP`, `ELF_HWCAP2`, `ELF_PLATFORM`, `ELF_BASE_PLATFORM`, PPC64-only `SET_PERSONALITY`, `elf_read_implies_exec`, `ARCH_HAS_SETUP_ADDITIONAL_PAGES`, `arch_setup_additional_pages()`, `ARCH_DLINFO`, `COMPAT_ARCH_DLINFO`, `relocate()`, and `struct func_desc`.

## Control flow
Loader code uses these macros to validate ELF machine type, set task ABI flags, initialize registers for new images, determine PIE base and stack randomization, copy registers into core dumps, and emit PowerPC-specific auxv entries including cache geometry and vDSO information.

## Dependencies
Depends on `linux/sched.h`, `asm/page.h`, `asm/string.h`, and `uapi/asm/elf.h`, plus many arch globals such as `cur_cpu_spec`, cache size exports, and min-sigframe helpers.

## Integration points
Used by the ELF binary loader, core-dump generation, vDSO setup, glibc/ld.so-facing auxv generation, and PPC64 ABI handling.

## Risks
This file is ABI-heavy. Subtle changes affect loader behavior, hwcap advertisement, ELFv1/ELFv2 selection, stack layout, and userspace library dispatch.

## Test/build signals
Build signals are successful binfmt_elf integration. Runtime confidence comes from loading 32-bit and 64-bit binaries, correct auxv contents, and valid core dumps across PowerPC ABIs.
