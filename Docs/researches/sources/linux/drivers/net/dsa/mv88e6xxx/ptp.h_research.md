# Research: sources/linux/drivers/net/dsa/mv88e6xxx/ptp.h

## Purpose

This header declares the mv88e6xxx PTP operation tables and setup/free entry points. It allows chip descriptions and driver lifecycle code to attach the PTP implementation in `ptp.c`.

## Important APIs and Data Structures

- `extern const struct mv88e6xxx_ptp_ops mv88e6165_ptp_ops`, `mv88e6352_ptp_ops`, and `mv88e6390_ptp_ops` expose family-specific PTP capabilities.
- `mv88e6xxx_ptp_setup()` initializes and registers the PTP hardware clock for a chip.
- `mv88e6xxx_ptp_free()` tears down delayed work and unregisters the PTP clock.

## Control Flow

The header has no runtime control flow. It provides declarations that other mv88e6xxx files use during chip probe and remove paths.

## Dependencies

The header includes `chip.h` so `struct mv88e6xxx_chip` and `struct mv88e6xxx_ptp_ops` are available. It relies on PTP-related types being defined by the broader driver and kernel includes.

## Integration Points

Chip operation tables reference the declared `mv88e6xxx_ptp_ops` instances. Probe and teardown code call `mv88e6xxx_ptp_setup()` and `mv88e6xxx_ptp_free()` when a chip advertises PTP support.

## Risks

Prototype drift between the header and `ptp.c` would break builds. Selecting the wrong exported ops structure for a chip would expose incorrect timestamp registers or unsupported filters.

## Test and Build Signals

Compilation with mv88e6xxx PTP-capable chip tables is the direct build signal. Runtime validation is covered by the PTP setup and PHC behavior described for `ptp.c`.
