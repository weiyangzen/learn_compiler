# Research: sources/linux/arch/mips/include/asm/elf.h

## Purpose
Much of this is taken from binutils and GNU libc. It captures ABI rules that the loader, core-dump code, and toolchain-facing logic must agree on.

## Important APIs/Data Structures
Key structs include `struct mips_elf_abiflags_v0`, `struct pt_regs`, `struct elfhdr`, `struct mips_abi`, `struct linux_binprm`, `struct arch_elf_state`. Typedef aliases include `elf_greg_t`, `elf_fpreg_t`. Exported entry points include `mips_dump_regs32()`, `mips_dump_regs64()`, `arch_setup_additional_pages()`, `arch_elf_pt_proc()`, `arch_check_elf()`, `mips_set_personality_nan()`, `mips_set_personality_fp()`, `mips_elf_read_implies_exec()`. The macro surface is anchored by `EF_MIPS_ARCH_1`, `EF_MIPS_ARCH_2`, `EF_MIPS_ARCH_3`, `EF_MIPS_ARCH_4`, `EF_MIPS_ARCH_5`, `EF_MIPS_ARCH_32`, `EF_MIPS_ARCH_64`, `EF_MIPS_ARCH_32R2`, `EF_MIPS_ARCH_64R2`, `EF_MIPS_ABI_O32`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `mips_set_personality_nan()`, `mips_set_personality_fp()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `linux/auxvec.h`, `linux/fs.h`, `linux/mm_types.h`, `uapi/linux/elf.h`, `asm/current.h`, `asm/hwcap.h`. Compile-time variation is controlled by `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_MIPS_O32_FP64_SUPPORT`, `CONFIG_MIPS32_N32`, `CONFIG_MIPS32_O32`, `CONFIG_MIPS32_COMPAT`, `CONFIG_MIPS_FP_SUPPORT`.

## Integration Points
ELF loading, compat handling, and core-dump code must stay consistent with these ABI definitions.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong. Configuration-gated sections increase the chance that uncommon MIPS builds drift without regular compile coverage.

## Test/Build Signals
The header is 522 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Meaningful coverage requires the matching MIPS configuration options to be enabled, not just generic builds.
