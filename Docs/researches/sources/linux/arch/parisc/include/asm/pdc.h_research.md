# Research: sources/linux/arch/parisc/include/asm/pdc.h

## Purpose
Architecture header that defines PARISC Processor Dependent Code firmware call ABI and platform firmware data structures.

## Important APIs/Data Structures
Named structures: `struct pdc_module_path`, `struct pdc_memory_table`. Defined inline/local routines: `os_id_to_string`. Important macros/constants: `PDC_TYPE_ILLEGAL`, `PDC_TYPE_PAT`, `PDC_TYPE_SYSTEM_MAP`, `PDC_TYPE_SNAKE`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`, `CONFIG_64BIT`.

## Dependencies
Direct include dependencies: `uapi/asm/pdc.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`, `CONFIG_64BIT`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior. Configuration splits under `__ASSEMBLER__`, `CONFIG_64BIT` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here. Because the file touches ABI-facing headers, syscall or userspace compatibility tests are especially relevant.
