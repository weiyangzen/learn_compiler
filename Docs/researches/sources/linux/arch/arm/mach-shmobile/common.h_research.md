# Research: sources/linux/arch/arm/mach-shmobile/common.h

## Purpose
This header centralizes the shared declarations for mach-shmobile boot vectors, SMP hooks, suspend operations, and late-init helpers. It is the main cross-file contract tying the assembly boot stubs to the C setup code.

## Important APIs/Data Structures
Important declarations include `shmobile_boot_vector`, `shmobile_boot_vector_gen2`, `shmobile_smp_boot`, `shmobile_smp_sleep`, `shmobile_smp_hook()`, SCU/APMU helper prototypes, and the global `struct platform_suspend_ops shmobile_suspend_ops`. The inline `shmobile_init_late()` encapsulates optional suspend registration.

## Control Flow
There is little local flow besides the `CONFIG_SUSPEND` inline stubs and the `shmobile_init_late()` helper calling `shmobile_suspend_init()`. The broader runtime flow is that machine setup code calls into functions declared here, and assembly boot vectors referenced here become per-CPU entry points.

## Dependencies
It depends on ARM SMP and suspend infrastructure types plus the matching definitions in `headsmp*.S`, `platsmp*.c`, and `suspend.c`. Conditional inline stubs keep consumers simple when suspend is disabled.

## Integration Points
Almost every Renesas file in this subset includes or relies on this header. It connects setup files, SMP implementations, suspend logic, and the machine-descriptor `.init_late` callbacks through one stable declaration set.

## Risks
These declarations are low-level and global; mismatches between declarations and assembly symbol layouts would break boot in ways the compiler cannot fully catch. The shared global boot-vector variables also mean several back ends must coordinate carefully rather than owning isolated state.

## Test/Build Signals
Build signals include successful linkage of all declared symbols across assembly and C units. Runtime signals include working secondary CPU boot, correct suspend-op installation in late init, and clean hotplug/sleep transitions.
