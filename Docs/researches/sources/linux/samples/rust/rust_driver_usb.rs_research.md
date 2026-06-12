# Research: sources/linux/samples/rust/rust_driver_usb.rs

## Purpose
Show a minimal Rust USB driver.

## Important APIs/Data Structures
Uses `usb_device_table!`, `usb::Driver`, `usb::Interface<Core>`, and `module_usb_driver!`. `SampleDriver` owns an `ARef<usb::Interface>`.

## Control Flow
The USB core matches vendor/product `0x1234:0x5678`, calls probe, logs that the sample probed, and stores an interface reference. Disconnect logs device removal.

## Dependencies
Requires Rust and built-in USB support (`USB=y`).

## Integration Points
Integrates Rust driver traits with USB ID matching and interface lifetime management.

## Risks
No endpoint or descriptor handling is implemented, so it is only a binding example.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DRIVER_USB`; runtime signal is probe/disconnect logs for a matching USB interface.
