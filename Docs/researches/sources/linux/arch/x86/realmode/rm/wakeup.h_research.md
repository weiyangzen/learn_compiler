# Research: sources/linux/arch/x86/realmode/rm/wakeup.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: ARCH_X86_KERNEL_ACPI_RM_WAKEUP_H, WAKEUP_HEADER_OFFSET, WAKEUP_HEADER_SIGNATURE, WAKEUP_BEHAVIOR_RESTORE_MISC_ENABLE, WAKEUP_BEHAVIOR_RESTORE_CR4, WAKEUP_BEHAVIOR_RESTORE_EFER
- Preprocessor-visible definitions include: ARCH_X86_KERNEL_ACPI_RM_WAKEUP_H, WAKEUP_HEADER_OFFSET, WAKEUP_HEADER_SIGNATURE, WAKEUP_BEHAVIOR_RESTORE_MISC_ENABLE, WAKEUP_BEHAVIOR_RESTORE_CR4, WAKEUP_BEHAVIOR_RESTORE_EFER
- Exposed or relied-on interfaces are informed by includes such as: linux/types.h

## Control Flow
- Consumers typically include the header and then use symbols such as: ARCH_X86_KERNEL_ACPI_RM_WAKEUP_H, WAKEUP_HEADER_OFFSET, WAKEUP_HEADER_SIGNATURE, WAKEUP_BEHAVIOR_RESTORE_MISC_ENABLE, WAKEUP_BEHAVIOR_RESTORE_CR4, WAKEUP_BEHAVIOR_RESTORE_EFER

## Dependencies
- Direct includes: linux/types.h

## Integration Points
- Integrates with the x86 boot/real-mode trampoline path and generated `realmode` binary artifacts.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
