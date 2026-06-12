# Research: sources/linux/samples/rust/rust_soc.rs

## Purpose
Show a Rust platform driver registering SoC identity attributes.

## Important APIs/Data Structures
`SampleSocDriver` stores a platform device reference and pinned `soc::Registration`. Probe constructs `soc::Attributes` with machine, family, revision, serial number, and SoC ID strings.

## Control Flow
Platform probe matches ACPI or OF IDs, creates owned `CString` attributes inside a pin-init scope, registers them with the SoC bus, and stores the registration for lifetime cleanup.

## Dependencies
Requires Rust platform support and `SOC_BUS`.

## Integration Points
Integrates platform probing with SoC device registration and attribute exposure.

## Risks
All attribute values are hard-coded sample data.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_SOC`; runtime signal is probe logging and SoC attributes appearing through the SoC bus interface.
