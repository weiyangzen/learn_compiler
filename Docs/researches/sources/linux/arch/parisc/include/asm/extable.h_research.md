# Research: sources/linux/arch/parisc/include/asm/extable.h

## Purpose
Architecture header that defines PARISC exception-table helpers for fault fixups in low-level code.

## Important APIs/Data Structures
Named structures: `struct pt_regs`, `struct exception_table_entry`. Primary exported declarations: `fixup_exception`. Important macros/constants: `ARCH_HAS_RELATIVE_EXTABLE`, `ASM_EXCEPTIONTABLE_ENTRY`, `ASM_EXCEPTIONTABLE_VAR`, `ASM_EXCEPTIONTABLE_ENTRY_EFAULT`, `swap_ex_entry_fixup`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Direct include dependencies: `asm/ptrace.h`, `linux/compiler.h`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
