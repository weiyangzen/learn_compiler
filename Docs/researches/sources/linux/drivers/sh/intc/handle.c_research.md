# Research: sources/linux/drivers/sh/intc/handle.c

## Purpose
Builds packed register handles for INTC mask, priority, sense, and acknowledge operations from platform hardware descriptors.

## Important APIs/Data Structures
Uses `ack_handle[INTC_NR_IRQS]` and exports internal helpers `intc_get_mask_handle`, `intc_get_prio_handle`, `intc_get_sense_handle`, `intc_set_ack_handle`, `intc_get_ack_handle`, and `intc_enable_disable_enum`.

## Control Flow
Mask and priority lookup scan descriptor arrays for matching enum ids, choose write-versus-modify and enable-versus-mask modes based on available set/clear registers, encode register indexes/field width/shift into packed handles, and optionally retry through group ids. Ack lookup builds a modify-enable handle for ack registers. `intc_enable_disable_enum` walks all matching mask and priority fields for an enum and applies enable or disable writes before/after IRQ registration.

## Dependencies
Depends on `struct intc_desc` hardware tables from `<linux/sh_intc.h>`, packed-handle macros and register-index lookup in `internals.h`, raw spinlocks indirectly through callers, and register access tables from `access.c`.

## Integration Points
`core.c` uses this file to select primary/secondary IRQ masking methods, initialize forced bits, set ack handles, and populate priority/sense lists. `chip.c` uses ack and priority metadata at runtime.

## Risks
Group fallback can hide missing per-source mask or priority descriptors but may reduce control granularity. Field index arithmetic assumes descriptor arrays match register widths. Priority handles used as primary masking methods are deliberately marked `REG_FN_ERR` for later direct priority writes. Missing handles can lead to warnings or registration failure in `core.c`.

## Test/Build Signals
Build with base INTC. Runtime validation should include descriptors with dual set/clear registers, single enable/mask registers, grouped sources, priority-only sources, ack registers, sense registers, and force-enable/disable enum lists.
