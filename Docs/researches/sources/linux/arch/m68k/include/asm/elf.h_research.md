# Research: sources/linux/arch/m68k/include/asm/elf.h

## Purpose
This header defines the m68k ELF ABI details used by the kernel loader, core-dump logic, and FDPIC support.

## Important APIs/Data Structures
It defines relocation constants `R_68K_*`, register-set types `elf_greg_t`, `elf_gregset_t`, and `elf_fpregset_t`, and ABI macros such as `elf_check_arch`, `ELF_CLASS`, `ELF_DATA`, `ELF_ARCH`, `ELF_PLAT_INIT`, `ELF_FDPIC_PLAT_INIT`, `ELF_EXEC_PAGESIZE`, `ELF_ET_DYN_BASE`, `ELF_CORE_COPY_REGS`, `ELF_HWCAP`, and `ELF_PLATFORM`.

## Control Flow
Most behavior is macro-driven. `elf_check_arch()` filters binaries by `EM_68K`. `ELF_PLAT_INIT` and `ELF_FDPIC_PLAT_INIT` initialize architecture-specific startup registers, and `ELF_CORE_COPY_REGS` serializes trap and switch-stack register state into the core-dump register array.

## Dependencies
It depends on `asm/ptrace.h`, `asm/user.h`, register layout definitions such as `struct user_regs_struct`, `struct user_m68kfp_struct`, and helper routines like `rdusp()`.

## Integration Points
It integrates with `execve` ELF loading, core-dump generation, userspace debuggers, and FDPIC binary support.

## Risks
The core-register copy layout is architecture-sensitive and easy to break if trap-frame or switch-stack structures change. Load-address constants and page-size selection also directly affect user ABI behavior.

## Test/Build Signals
Signals include successful execution of ELF binaries, correct core dumps, and correct register initialization for normal and FDPIC binaries across Sun3/ColdFire and other m68k variants.
