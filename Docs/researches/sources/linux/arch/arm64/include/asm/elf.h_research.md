# Research: sources/linux/arch/arm64/include/asm/elf.h

## Purpose
Defines arm64 ELF relocation constants, platform strings, core-dump register conventions, BTI-related ELF property parsing, and compatibility hooks for 32-bit ELF execution.

## Important APIs/Data Structures
- Structs: `linux_binprm`, `arch_elf_state`, `file`.
- Functions and entry points: `arch_parse_elf_property`, `arch_elf_pt_proc`, `arch_check_elf`, `arch_setup_additional_pages`, `compat_elf_check_arch`, `aarch32_setup_additional_pages`.
- Important macros/constants: `__ASM_ELF_H`, `R_ARM_NONE`, `R_AARCH64_NONE`, `R_AARCH64_ABS64`, `R_AARCH64_ABS32`, `R_AARCH64_ABS16`, `R_AARCH64_PREL64`, `R_AARCH64_PREL32`, `R_AARCH64_PREL16`, `R_AARCH64_MOVW_UABS_G0`, ....

## Control Flow
The file is mostly declarative but does contain small parsing helpers for ELF properties and architecture checks. Those helpers gate BTI state and architecture acceptance for binaries and interpreters.

## Dependencies
- Direct header dependencies: `<asm/hwcap.h>`, `<asm/ptrace.h>`, `<asm/user.h>`, `<uapi/linux/elf.h>`, `<linux/bug.h>`, `<linux/errno.h>`, `<linux/fs.h>`, `<linux/types.h>`, ....
- Configuration gates visible in this file: `CONFIG_ARM64_FORCE_52BIT`, `CONFIG_COMPAT`, `CONFIG_COMPAT_VDSO`.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Used by the ELF loader, core-dump code, userspace HWCAP exposure, signal ABI definitions, and compat execution support.

## Risks
ELF ABI changes have broad user impact. Wrong relocation constants or property parsing can make binaries fail only on certain loaders or mitigation states.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_FORCE_52BIT`, `CONFIG_COMPAT`, `CONFIG_COMPAT_VDSO`, so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
