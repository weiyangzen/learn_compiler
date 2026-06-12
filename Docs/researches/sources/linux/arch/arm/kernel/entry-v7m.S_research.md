# Research: sources/linux/arch/arm/kernel/entry-v7m.S

## Purpose
Implements exception entry, PendSV-based context switching, and vector-table definitions for ARMv7-M style systems.

## Important APIs/Data Structures
Exports `__invalid_entry`, `__irq_entry`, `__pendsv_entry`, `__switch_to`, and `vector_table`. Uses `exc_ret`, v7-M exception-stack conventions, and macros from `entry-header.S`.

## Control Flow
IRQ entry saves/restores the exception frame and dispatches into the generic IRQ path. PendSV entry handles deferred context switching. `__switch_to` updates thread state for task switches in the M-profile environment. The file also emits the actual vector table with the reset and exception entries.

## Dependencies
Depends on v7-M support macros, page/thread headers, and shared entry helpers.

## Integration Points
Serves as the M-profile alternative to the A/R-profile exception code in `entry-armv.S`, integrating with the scheduler, IRQ core, and startup vector placement.

## Risks
M-profile exception semantics differ significantly from classic ARM modes. Stack-frame or exception-return mistakes here break all interrupts and task switches on v7-M systems.

## Test/Build Signals
Successful boot, interrupt delivery, and context switching on v7-M kernels are the key runtime signals. Build success requires the shared entry macros and vector definitions to resolve correctly.
