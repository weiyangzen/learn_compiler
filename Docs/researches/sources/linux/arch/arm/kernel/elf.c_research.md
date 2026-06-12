# Research: sources/linux/arch/arm/kernel/elf.c

## Purpose
Implements ARM ELF ABI checks, task personality selection, executable-stack policy, and FDPIC layout details.

## Important APIs/Data Structures
Exports `elf_check_arch`, `elf_set_personality`, and `arm_elf_read_implies_exec`; conditionally defines `elf_fdpic_arch_lay_out_mm()`. Uses `elf32_hdr`, `current->personality`, `elf_hwcap`, thread flags like `TIF_USING_IWMMXT`, and FDPIC parameter structures.

## Control Flow
`elf_check_arch()` validates machine type, entry alignment, ABI flags, APCS26 capability, and VFP requirements. `elf_set_personality()` forces Linux personality, toggles 32-bit address limits for OABI APCS26 binaries, and enables or disables iWMMXt usage depending on ABI/float attributes. `arm_elf_read_implies_exec()` returns a permissive policy for default stacks and pre-ARMv6 CPUs. FDPIC setup fixes load addresses and stack placement.

## Dependencies
Depends on ELF constants, scheduler/current task context, ARM hardware capability bits, and optional FDPIC support.

## Integration Points
Hooks into Linux binary loading for ARM executables, affecting whether binaries are accepted, how their personality flags are set, and whether iWMMXt is made available to userspace threads.

## Risks
ABI and hwcap interpretation here directly affects user binary compatibility and security semantics such as implied executability. Incorrect iWMMXt enabling could conflict with FPA usage assumptions.

## Test/Build Signals
Successful execution of ARM ELF binaries across OABI/EABI, Thumb, VFP, and FDPIC variants is the practical signal. Rejection paths return failure cleanly at load time.
