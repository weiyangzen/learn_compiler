# Research: sources/linux/samples/rust/rust_driver_faux.rs

## Purpose
Demonstrate creating a faux device from a Rust module.

## Important APIs/Data Structures
Uses `faux::Registration` stored in `SampleModule` to own the device lifetime.

## Control Flow
Module init logs startup, registers a faux device named `rust-faux-sample-device`, logs through the device, and returns the registration for cleanup on drop.

## Dependencies
Requires Rust kernel support and the faux device API.

## Integration Points
Integrates module lifetime with faux device registration.

## Risks
No operational device functionality is provided; it is only a registration sample.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DRIVER_FAUX`; runtime logs show initialization and faux-device message.
