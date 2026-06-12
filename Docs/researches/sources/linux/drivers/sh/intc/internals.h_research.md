# Research: sources/linux/drivers/sh/intc/internals.h

## Purpose
Defines private data structures, packed-handle encoding, SMP register helpers, shared globals, and cross-file prototypes for the SH INTC implementation.

## Important APIs/Data Structures
Key macros are `_INTC_MK`, `_INTC_SHIFT`, `_INTC_WIDTH`, `_INTC_FN`, `_INTC_MODE`, `_INTC_ADDR_E`, `_INTC_ADDR_D`, `INTC_REG`, and `SMP_NR`. Key structures are `intc_handle_int`, `intc_window`, `intc_map_entry`, `intc_subgroup_entry`, and `intc_desc_int`. It declares internal APIs from `access.c`, `balancing.c`, `chip.c`, `core.c`, `handle.c`, `irqdomain.c`, and `virq.c`.

## Control Flow
This header has no runtime control flow. It defines how runtime code interprets compact handles and locates controller-private state from Linux IRQ chips.

## Dependencies
Depends on IRQ, irqdomain, radix tree, device, list, and SuperH INTC descriptor headers. SMP behavior is conditional on `CONFIG_SMP`; balancing behavior is conditional on `CONFIG_INTC_BALANCING`.

## Integration Points
Included by all files in `drivers/sh/intc`. It is the internal ABI between registration, handle construction, register access, irq_chip operations, VIRQ handling, userimask, and debugfs mapping.

## Risks
Packed-handle bit allocation constrains field widths and register indexes. `get_intc_desc` assumes the IRQ chip embedded in `struct intc_desc_int` is installed on the IRQ. Stubs must exactly match optional feature implementations to keep base builds linkable. Any structure layout change affects all internal users.

## Test/Build Signals
Build all combinations of base INTC, SMP, balancing, userimask, and mapping debug. Runtime signals are indirect: correct mask/priority/sense/ack behavior, valid enum lookup, and subgroup VIRQ allocation.
