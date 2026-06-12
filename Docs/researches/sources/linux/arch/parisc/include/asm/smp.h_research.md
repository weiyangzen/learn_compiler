# Research: sources/linux/arch/parisc/include/asm/smp.h

## Purpose
Architecture header that defines PARISC SMP boot and IPI declarations plus CPU-ID mapping helpers.

## Important APIs/Data Structures
Typedefs/aliases: `address_t`. Defined inline/local routines: `smp_send_all_nop`. Important macros/constants: `PDC_OS_BOOT_RENDEZVOUS`, `PDC_OS_BOOT_RENDEZVOUS_HI`, `cpu_number_map`, `cpu_logical_map`, `raw_smp_processor_id`, `NO_PROC_ID`, `ANY_PROC_ID`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `CONFIG_SMP`, `__ASSEMBLER__`.

## Dependencies
Direct include dependencies: `linux/bitops.h`, `linux/threads.h`, `linux/cpumask.h`. Behavior/layout depends on config guards such as `CONFIG_SMP`, `__ASSEMBLER__`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Configuration splits under `CONFIG_SMP`, `__ASSEMBLER__` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
