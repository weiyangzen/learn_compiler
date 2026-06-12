# Research: sources/linux/drivers/acpi/acpica/evgpeblk.c

## Purpose
`evgpeblk.c` creates, installs, initializes, and destroys GPE blocks. It translates firmware-described GPE register ranges into ACPICA’s register/event descriptor arrays, links blocks onto interrupt descriptors, initializes hardware state for each register pair, and tears all of that down safely when blocks are removed.

## Important APIs And Data Structures
- Internal installers: `acpi_ev_install_gpe_block()` and `acpi_ev_create_gpe_info_blocks()`.
- Public lifecycle helpers: `acpi_ev_create_gpe_block()` and `acpi_ev_delete_gpe_block()`.
- Main structures: `struct acpi_gpe_block_info`, `struct acpi_gpe_register_info`, `struct acpi_gpe_event_info`, and `struct acpi_gpe_xrupt_info`.
- Hardware-facing fields per register include `status_address`, `enable_address`, `enable_for_run`, `enable_for_wake`, `mask_for_run`, and base GPE numbering.

## Control Flow
Creation starts with `acpi_ev_create_gpe_block()`, which allocates a `struct acpi_gpe_block_info`, fills in addressing, register counts, base GPE number, interrupt number, and owning namespace node, then calls `acpi_ev_create_gpe_info_blocks()` to allocate the parallel register-info and event-info arrays.

`acpi_ev_create_gpe_info_blocks()` allocates and zeroes the register and event arrays, wires every `event_info` entry to its containing register, computes the status/enable register addresses for each register pair, and then initializes hardware by disabling all enables and clearing any pending status bits for each byte register. This gives ACPICA a clean starting point independent of firmware leftovers.

After the structures exist, `acpi_ev_install_gpe_block()` acquires the event mutex, obtains or creates the interrupt descriptor via `acpi_ev_get_gpe_xrupt_block()`, and links the new block at the end of that interrupt line’s block list under the GPE spinlock.

Deletion through `acpi_ev_delete_gpe_block()` acquires the event mutex, disables all GPEs in the block, decides whether the owning interrupt descriptor also needs deletion, unlinks the block from the xrupt list under lock, decrements the global current GPE count, and frees the block plus its register/event arrays.

## Dependencies
- GPE interrupt-descriptor helpers from `evgpeutil.c`.
- Hardware register operations from the ACPI hardware/event layer.
- Namespace/device ownership because device-backed GPE blocks hang from namespace objects.
- ACPICA mutex and spinlock primitives for event-list synchronization.

## Integration Points
- `evgpeinit.c` uses this file to build the FADT-defined GPE0/GPE1 blocks.
- Device-specific GPE block installation APIs elsewhere in ACPICA rely on the same constructors.
- Runtime dispatch in `evgpe.c` consumes the register/event arrays laid out here.

## Risks
- Hardware initialization writes every status register with `0xFF` and every enable register with `0x00`; changing that policy could expose stale firmware-programmed GPE state.
- The interrupt-block list is shared under both a mutex and a spinlock, so lock-order mistakes would be catastrophic.
- Global GPE count accounting and xrupt deletion must stay synchronized with the block list or later enumeration APIs will misbehave.
- If allocation of one info array succeeds and the second fails, cleanup paths must remain correct to avoid leaks.

## Test/Build Signals
- Error logging clearly reports allocation failures and interrupt-handler installation issues propagating from the xrupt helper.
- Useful tests include GPE block creation for different space IDs and base numbers, removal of the last block on an interrupt, and repeated create/delete cycles validating hardware disable/clear behavior.
- The code is active only on non-reduced-hardware builds.
