# Research: sources/linux/drivers/char/tpm/tpm_tis_synquacer.c

## Purpose
- Adapts the generic TIS core to the Socionext SynQuacer MMIO TPM implementation.
- Works around the platform's access ordering limitations by customizing register byte order and access granularity.

## Important APIs and Data Structures
- `struct tpm_tis_synquacer_info` carries the MMIO resource and IRQ mode into init.
- `struct tpm_tis_synquacer_phy` embeds the shared `struct tpm_tis_data` plus the mapped MMIO base.
- `tpm_tis_synquacer_read_bytes()` and `tpm_tis_synquacer_write_bytes()` implement the custom byte-wise access ordering required by the platform.
- `tpm_tis_synquacer_init()` maps the resource and delegates registration to `tpm_tis_core_init()`.

## Control Flow
- Platform probe gets the MMIO resource, forces `irq = -1`, and calls the custom init helper.
- The PHY read/write callbacks perform byte-wise access even for 16/32-bit logical operations, and 32-bit writes are emitted in descending byte order.
- Remove unregisters the chip and invokes `tpm_tis_remove()`.

## Dependencies
- Depends on platform, OF, and ACPI enumeration plus the shared TIS core.
- Uses generic TPM PM callbacks via `tpm_tis_resume`.

## Integration Points
- Registers as `tpm_tis_synquacer` with both OF and ACPI IDs.
- Provides a specialized PHY layer while still reusing the bulk of the shared TIS protocol engine.

## Risks
- The platform-specific descending-order write quirk is easy to break if the code is refactored toward normal MMIO assumptions.
- IRQs are disabled entirely in this wrapper, so all waits rely on polling through the common TIS core.
- Because the wrapper is thin, any misunderstanding of SynQuacer register ordering would surface as generic TIS protocol failures that are harder to trace back here.

## Test/Build Signals
- Build signal: straightforward platform-driver registration with ACPI/OF match tables.
- Runtime signal: success depends on the common TIS core reaching chip registration after the custom PHY callbacks are installed.
- Fault signal: MMIO resource lookup failure or common-core initialization failure are the dominant error surfaces.
