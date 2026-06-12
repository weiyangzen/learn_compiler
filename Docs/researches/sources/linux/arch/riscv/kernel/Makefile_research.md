# Research: sources/linux/arch/riscv/kernel/Makefile

## Purpose
Describes how the RISC-V kernel directory is built: object selection, config-dependent subdirectories, and special compile flags for fragile early-boot objects.

## Important APIs/Data Structures
- Kbuild-facing lines are the real API surface here: `CFLAGS_syscall_table.o	+= $(call cc-disable-warning, override-init)`, `CFLAGS_compat_syscall_table.o += $(call cc-disable-warning, override-init)`, `AFLAGS_kexec_relocate.o := -mcmodel=medany $(call cc-option,-mno-relax)`, `CFLAGS_alternative.o := -mcmodel=medany`, `CFLAGS_cpufeature.o := -mcmodel=medany`, `CFLAGS_sbi_ecall.o := -mcmodel=medany`, `CFLAGS_REMOVE_alternative.o = $(CC_FLAGS_FTRACE)`, `CFLAGS_REMOVE_cpufeature.o = $(CC_FLAGS_FTRACE)`.

## Control Flow
Kbuild evaluates feature guards in order, first assigning warning suppressions and custom flags, then enabling or removing instrumentation for special objects such as `alternative.o`, `cpufeature.o`, and `sbi_ecall.o`, and finally appending objects or subdirectories behind `CONFIG_*` switches.

## Dependencies
- This file has little or no explicit include surface; it depends mainly on surrounding Kbuild rules or on being included from neighboring architecture code.
- Compile-time behavior is gated by `CONFIG_KEXEC_CORE`, `CONFIG_RISCV_ALTERNATIVE_EARLY`, `CONFIG_FTRACE`, `CONFIG_RELOCATABLE`, `CONFIG_KASAN`, `CONFIG_FORTIFY_SOURCE`, `CONFIG_RISCV_ALTERNATIVE`, `CONFIG_MMU`.
- Downstream build dependencies are expressed through `CFLAGS_syscall_table.o	+= $(call cc-disable-warning, override-init)`, `CFLAGS_compat_syscall_table.o += $(call cc-disable-warning, override-init)`, `AFLAGS_kexec_relocate.o := -mcmodel=medany $(call cc-option,-mno-relax)`, `CFLAGS_alternative.o := -mcmodel=medany`, `CFLAGS_cpufeature.o := -mcmodel=medany`, `CFLAGS_sbi_ecall.o := -mcmodel=medany`, `CFLAGS_REMOVE_alternative.o = $(CC_FLAGS_FTRACE)`, `CFLAGS_REMOVE_cpufeature.o = $(CC_FLAGS_FTRACE)`.

## Integration Points
This file is the integration hub for the entire `arch/riscv/kernel` subtree. Its object lists decide whether ACPI, SBI, vector, module, compat, vDSO, and errata support are present in the final kernel.

## Risks
Wrong flag combinations can make early patching code unusable before the MMU is on, or can omit architecture features silently if the `obj-$(CONFIG_...)` wiring drifts from the code.

## Test/Build Signals
The build itself is the signal here: missing objects, bad flags, or wrong config combinations fail during Kbuild, link, or very early boot.
