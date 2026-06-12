# Research: sources/linux/drivers/sh/intc/access.c

## Purpose
Provides low-level register-address translation, packed-handle field helpers, and dispatch tables for testing, writing, modifying, enabling, and disabling INTC register fields.

## Important APIs/Data Structures
Exports internal helpers `intc_phys_to_virt`, `intc_get_reg`, `intc_set_field_from_handle`, `intc_get_field_from_handle`, and function pointer tables `intc_reg_fns`, `intc_enable_fns`, `intc_disable_fns`, and `intc_enable_noprio_fns`.

## Control Flow
Physical addresses are converted through controller windows when present; otherwise they are treated as direct addresses. Handles encode function, mode, width, shift, and enable/disable register indexes. Test/write/modify helpers perform raw 8/16/32-bit accesses and read back after writes to defeat posting. Mode helpers convert enable/disable operations into field, zero, or priority writes, and the exported tables let chip/handle code invoke the right operation by packed handle metadata.

## Dependencies
Depends on `internals.h` handle macros, controller register arrays, raw MMIO accessors, local IRQ save/restore for read-modify-write, and priority levels from `core.c`.

## Integration Points
Used by `chip.c`, `handle.c`, `balancing.c`, and `virq.c` to manipulate INTC mask, priority, sense, ack, distribution, and subgroup registers.

## Risks
Packed handle encoding supports only limited address indexes and widths; invalid handles can select wrong function table entries. RMW helpers disable local IRQs but still require higher-level locking for cross-CPU/shared register semantics. `intc_get_reg` ends in `BUG()` if a descriptor references an unregistered address.

## Test/Build Signals
Build with base INTC. Runtime validation comes from successful mask/unmask, priority, ack, sense, distribution, and VIRQ subgroup operations on 8/16/32-bit register descriptors, including windowed and direct address cases.
