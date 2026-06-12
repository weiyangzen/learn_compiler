# Research: sources/linux/arch/parisc/include/asm/elf.h

## Purpose
Architecture header that defines PARISC ELF ABI constants, relocation records, and function-descriptor support.

## Important APIs/Data Structures
Named structures: `struct task_struct`, `struct pt_regs`, `struct linux_binprm`. Typedefs/aliases: `elf_greg_t`, `elf_fpreg_t`. Primary exported declarations: `set_personality`, `clear_thread_flag`, `set_thread_flag`, `memset`, `NEW_AUX_ENT`. Important macros/constants: `EM_PARISC`, `EF_PARISC_TRAPNIL`, `EF_PARISC_EXT`, `EF_PARISC_LSB`, `EF_PARISC_WIDE`, `EF_PARISC_NO_KABP`, `EF_PARISC_LAZYSWAP`, `EF_PARISC_ARCH`, `EFA_PARISC_1_0`, `EFA_PARISC_1_1`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `linux/types.h`. Behavior/layout depends on config guards such as `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
