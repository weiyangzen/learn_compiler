# Research: sources/linux/drivers/char/tpm/tpm_tis.c

## Purpose
- Supplies the standard MMIO-backed TPM TIS wrapper driver for PnP, platform, OF, and ACPI-enumerated TPM devices.
- Implements the MMIO read/write primitives and resource discovery, then delegates the real TPM protocol handling to `tpm_tis_core.c`.

## Important APIs and Data Structures
- `struct tpm_info` carries the memory resource and IRQ probing mode into the common init path.
- `struct tpm_tis_tcg_phy` combines `struct tpm_tis_data` with the mapped MMIO base.
- `tpm_tcg_read_bytes()` and `tpm_tcg_write_bytes()` implement the TIS PHY callbacks for byte, word, or dword MMIO access.
- `tpm_tis_init()` maps resources, applies module-parameter quirks, and calls `tpm_tis_core_init()`.

## Control Flow
- Module init optionally force-creates a platform device on x86, registers the platform driver, then registers the PnP driver if enabled.
- PnP or platform probe gathers the MMIO resource and IRQ value, then passes control to `tpm_tis_init()`.
- `tpm_tis_init()` rejects ACPI TPM2 devices that should be owned by the CRB driver, allocates the PHY object, ioremaps the resource, applies `interrupts`, `itpm`, and ACPI-based iTPM quirks, and enters `tpm_tis_core_init()`.
- Remove unregisters the chip and invokes `tpm_tis_remove()` for IRQ/MMIO cleanup.

## Dependencies
- Depends on ACPI, PnP, OF, raw MMIO helpers, and the TPM TIS core/header.
- Uses module parameters `interrupts`, `itpm`, `force`, and `hid` to alter probe behavior.

## Integration Points
- Wraps the common TIS core with MMIO PHY ops and bus-enumeration glue.
- Matches common TPM HIDs, platform DT compatibles, and ACPI TPM2 IDs for routing decisions.
- Exports no new TPM APIs itself; it is the default transport binding for many physical TPMs.

## Risks
- Driver selection around `IFX0102` is historically ambiguous with `tpm_infineon`, and the comment explicitly calls out that long-standing bug surface.
- Force-probing on x86 can bind hardware that firmware did not enumerate, which is useful for recovery but risky on unusual platforms.
- The ACPI TPM2 gating must remain aligned with CRB driver expectations or devices can be claimed by the wrong transport.

## Test/Build Signals
- Build signal: registration through both platform and PnP drivers plus PM hooks using `tpm_tis_resume`.
- Runtime signal: successful handoff into `tpm_tis_core_init()` should later emit the standard TPM version/device-id log from the core.
- Diagnostic signal: ACPI-table mismatch or missing MMIO resources fail early with clear `-ENODEV` or `-EINVAL` paths.
