# Research: sources/linux/arch/mips/include/asm/vermagic.h

## Purpose
Defines the processor-family portion of module vermagic strings for MIPS. It lets loadable modules encode which CPU family build assumptions they were compiled against.

## Important APIs/Data Structures
Prominent macros/constants: `MODULE_PROC_FAMILY`, `MODULE_KERNEL_TYPE`, `MODULE_ARCH_VERMAGIC`.

## Control Flow
Compile-time selection through a long `CONFIG_CPU_*` matrix that picks the correct `MODULE_PROC_FAMILY` string.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Consumed by module build logic and module loader compatibility checks.

## Risks
Wrong vermagic strings cause needless module rejection or, worse, acceptance of binaries built for incompatible CPU assumptions.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_BMIPS`, `CONFIG_CPU_MIPS32_R1`, `CONFIG_CPU_MIPS32_R2`, `CONFIG_CPU_MIPS32_R5`, `CONFIG_CPU_MIPS32_R6`, `CONFIG_CPU_MIPS64_R1`. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
