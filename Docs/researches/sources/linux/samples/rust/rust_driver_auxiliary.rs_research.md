# Research: sources/linux/samples/rust/rust_driver_auxiliary.rs

## Purpose
Demonstrate registering auxiliary devices from a Rust PCI parent driver and binding a Rust auxiliary driver to them.

## Important APIs/Data Structures
Uses `driver::Registration`, `pci::Adapter<ParentDriver>`, `auxiliary::Adapter<AuxiliaryDriver>`, `auxiliary::Registration`, and `Devres`. `ParentDriver` stores a `TypeId` and two auxiliary registrations.

## Control Flow
Module init registers both PCI and auxiliary drivers. PCI probe creates two auxiliary devices named from the module and `auxiliary`. Auxiliary probe logs the device ID and calls `ParentDriver::connect`, which retrieves the parent PCI device and parent private data.

## Dependencies
Requires Rust, PCI, and `AUXILIARY_BUS`.

## Integration Points
Shows cross-driver communication between a parent PCI device and child auxiliary devices.

## Risks
The sample assumes the auxiliary device parent is convertible to a bound PCI device with `ParentDriver` drvdata.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DRIVER_AUXILIARY`; runtime logs show PCI parent registration and auxiliary probes.
