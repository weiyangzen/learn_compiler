# Research: sources/linux/drivers/net/ethernet/sfc/ef10_regs.h

## Purpose
Defines EF10-family hardware register offsets, event fields, descriptor fields, and RX prefix layout constants used by low-level SFC NIC code.

## Important APIs/Data Structures
- `ER_DZ_*` constants describe BAR register offsets, strides, rows, and doorbell locations.
- `ESF_DZ_*`, `ERF_DZ_*`, `ESE_DZ_*`, and related `DD/EZ/FZ` aliases describe bit positions, widths, and enum values for events and descriptors.
- TX descriptor definitions cover option, VLAN, CRC/checksum, PIO, and TSO descriptors.
- RX event and prefix definitions expose status, checksum, VLAN, timestamp, byte count, and hash offsets.

## Control Flow
This header has no executable control flow. Its constants are consumed by register access macros and descriptor/event packing/unpacking code elsewhere in the driver.

## Dependencies
- Includes only header guards and generated-style register constants; it depends conceptually on common bitfield macros such as `EFX_QWORD_FIELD()` and `EFX_POPULATE_*()` used by consumers.

## Integration Points
- Used by EF10 NIC, event queue, RX, TX, and doorbell code to address hardware registers.
- Complements EF100-specific register headers by covering EF10-era datapath layouts.
- RX prefix constants feed packet hash, VLAN, length, and timestamp extraction paths.

## Risks
- Register constants must exactly match firmware/hardware specifications; small bitfield errors cause silent datapath breakage.
- Some fields are family-specific aliases (`DD`, `DZ`, `EZ`, `FZ`), so consumers must use the correct variant for the NIC generation.
- Duplicate-looking TX option definitions appear for related TSO formats; refactoring them mechanically would be risky.

## Test/Build Signals
- Build coverage catches missing macro names but not semantic register layout errors.
- Hardware smoke tests for RX/TX, interrupt moderation, MCDI events, and TSO are the meaningful validation signals.
