# Research: sources/linux/arch/openrisc/include/asm/smp.h

## Purpose
Declares OpenRISC SMP CPU-ID helpers and the architecture hooks for CPU discovery, IPI dispatch, and cross-call wiring.

## Important APIs/Data Structures
- declarations: `smp_init_cpus`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `set_smp_cross_call`, `handle_IPI`
- data structures/types: `struct cpumask`
- macros/constants: `__ASM_OPENRISC_SMP_H`, `raw_smp_processor_id`, `hard_smp_processor_id`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm/spr.h`, `asm/spr_defs.h`

## Integration Points
- Exposes declarations such as `smp_init_cpus`, `arch_send_call_function_single_ipi`, `arch_send_call_function_ipi_mask`, `set_smp_cross_call`, `handle_IPI` to other OpenRISC translation units.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
