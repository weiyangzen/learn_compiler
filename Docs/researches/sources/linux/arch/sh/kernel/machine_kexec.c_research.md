# Research: sources/linux/arch/sh/kernel/machine_kexec.c

## Purpose
Architecture-specific kexec and crash-shutdown support for SH.

## Important APIs/Data Structures
- Key functions: `native_machine_crash_shutdown()`, `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `kexec_info()`, `machine_kexec()`, `phys_to_virt()`, `reserve_crashkernel()`

## Control Flow
machine_kexec_prepare() allocates or otherwise prepares relocation resources, native_machine_crash_shutdown() performs crash-time shutdown actions, and machine_kexec() becomes the no-return path: it disables interrupts and ftrace, copies relocate_kernel into a reboot buffer, reports page-list details, and jumps into the relocation stub with the segment list and control page addresses.

## Dependencies
- Included headers indicate dependencies on `linux/mm.h`, `linux/kexec.h`, `linux/delay.h`, `linux/reboot.h`, `linux/numa.h`, `linux/ftrace.h`, `linux/suspend.h`, `linux/memblock.h`, `asm/mmu_context.h`, `asm/io.h`.

## Integration Points
Integrates with generic kexec/kdump infrastructure, ftrace state save/restore, suspend/cache/TLB maintenance, and the assembly relocator in relocate_kernel.S.

## Risks
This code runs after the kernel has committed to rebooting into a new image. It cannot fail safely and it depends on correct physical address handling plus a working relocation stub. Any bug tends to become a hard hang between kernels.

## Test/Build Signals
- Build signals are linkage of machine_kexec.o with relocate_kernel.o and the presence of the crash-shutdown hook under CONFIG_KEXEC_CORE. Runtime signals are successful kexec transitions and correct crashkernel memory reservation/use.
