# Research: sources/linux/samples/rust/rust_driver_platform.rs

## Purpose
Demonstrate a Rust platform driver with ACPI/OF matching and firmware property parsing.

## Important APIs/Data Structures
Uses `platform::Driver`, OF and ACPI ID tables, `FwNodeReferenceArgs`, `NArgs`, `CString`, and property reading helpers.

## Control Flow
Probe logs match info and, for OF nodes, calls `properties_parse`. That helper checks compatible strings, reads required/optional scalar and array properties, counts array elements, reads into `KVec`, and iterates child nodes for reference arguments.

## Dependencies
Requires Rust platform driver support and firmware nodes that provide the expected properties for the OF parse path.

## Integration Points
Connects platform bus probing with generic firmware-node property APIs.

## Risks
Required properties can fail probe in OF mode if missing. The included ACPI instructions are documentation comments, not executable setup.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DRIVER_PLATFORM`; probe logs and property logs indicate runtime behavior.
