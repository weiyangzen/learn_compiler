# Research: sources/linux/arch/parisc/include/asm/kexec.h

## Purpose
Defines PARISC kexec ABI details such as control-code placement and architecture machine state expectations.

## Important APIs/Data Structures
Named structures: `struct kimage_arch`, `struct pt_regs`. Important macros/constants: `KEXEC_SOURCE_MEMORY_LIMIT`, `KEXEC_DESTINATION_MEMORY_LIMIT`, `KEXEC_CONTROL_MEMORY_LIMIT`, `KEXEC_CONTROL_PAGE_SIZE`, `KEXEC_ARCH`, `ARCH_HAS_KIMAGE_ARCH`.

## Control Flow
The header establishes constants and declarations used when the kexec loader prepares a replacement kernel image.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Consumed by generic kexec code and PARISC machine-specific reboot/transition logic.

## Risks
Transition-state mistakes here lead to failed second-kernel boots or data loss during panic kexec.

## Test/Build Signals
Signals are successful build with `CONFIG_KEXEC` and actual kexec boot tests.
