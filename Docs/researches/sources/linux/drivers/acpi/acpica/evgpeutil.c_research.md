# Research: sources/linux/drivers/acpi/acpica/evgpeutil.c

## Purpose
`evgpeutil.c` provides shared GPE list and interrupt-descriptor utilities. It walks the global GPE topology, maps flat GPE indices to devices, creates and destroys interrupt-level descriptor blocks, and owns cleanup helpers for per-block GPE handlers.

## Important APIs And Data Structures
- Topology walk helper: `acpi_ev_walk_gpe_list()`.
- Index-to-device helper: `acpi_ev_get_gpe_device()`.
- Interrupt-descriptor lifecycle: `acpi_ev_get_gpe_xrupt_block()` and `acpi_ev_delete_gpe_xrupt()`.
- Handler cleanup helper: `acpi_ev_delete_gpe_handlers()`.
- Main structures are the linked `struct acpi_gpe_xrupt_info` list and each xrupt’s `struct acpi_gpe_block_info` chain.

## Control Flow
`acpi_ev_walk_gpe_list()` is a generic iterator. With `acpi_gbl_gpe_lock` held, it walks every interrupt descriptor and every block attached to that descriptor, invoking the caller’s callback once per block. `AE_CTRL_END` is treated as a nonerror early-termination signal.

`acpi_ev_get_gpe_device()` is a specialized callback used during enumeration. It advances a running base index by each block’s GPE count and, when the target flat index falls within the current block, returns the block’s device node if that block is device-backed rather than FADT-backed.

`acpi_ev_get_gpe_xrupt_block()` either finds an existing interrupt descriptor for a given interrupt number or allocates a new one, links it into the global list under the GPE spinlock, and installs an OS interrupt handler when the interrupt is not the SCI. This routine assumes the broader GPE lists are otherwise semaphore-protected and stable.

`acpi_ev_delete_gpe_xrupt()` removes an interrupt descriptor. SCI-associated descriptors are never fully removed; their block-list head is simply cleared. Non-SCI descriptors have their interrupt handler removed, are unlinked from the global list under lock, and are then freed.

## Dependencies
- OS interrupt installation/removal services.
- GPE interrupt handler entry point from `evgpe.c`.
- Global GPE spinlock and FADT SCI interrupt metadata.
- Event-mutex discipline in callers such as `evgpeblk.c`.

## Integration Points
- `evgpeblk.c` uses these helpers to bind or remove GPE blocks from interrupt descriptors.
- Enumeration and cleanup APIs elsewhere in ACPICA use the generic GPE-list walk callback interface.
- Runtime interrupt dispatch relies on xrupt descriptors created here.

## Risks
- The SCI interrupt is intentionally treated as permanent; deleting it like an ordinary xrupt would break core ACPI event handling.
- Interrupt-handler installation for non-SCI lines happens after the descriptor is linked into the list, so failure handling must not leave inconsistent topology visible.
- The flat-index mapping logic assumes stable block order and accurate `gpe_count` values.
- The iterator holds the global GPE spinlock while invoking callbacks, so callback behavior must stay extremely constrained.

## Test/Build Signals
- Errors surface primarily from interrupt-handler installation/removal failures.
- Tests should cover multiple xrupt lines, multiple blocks per interrupt, SCI versus non-SCI deletion, early-abort callbacks, and index-to-device mapping across FADT and device-backed blocks.
- As with other GPE files, this one is omitted on reduced-hardware configurations.
