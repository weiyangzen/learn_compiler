# Research: sources/linux/include/linux/property.h

## Purpose
Provides the unified firmware/device property API, abstracting device tree, ACPI, and software nodes through `fwnode_handle`.

## Important APIs/Data Structures
Important types include `enum dev_prop_type`, `struct property_entry`, `struct software_node_ref_args`, and `struct software_node`. APIs cover device and fwnode property reads, string matching, reference parsing, child/parent iteration, IRQ lookup, graph endpoint traversal, connection matching, property duplication, and software-node registration.

## Control Flow
Device helpers call through `dev_fwnode()` to fwnode helpers. Count helpers pass `NULL, 0` to array readers. Scoped child iteration uses cleanup attributes to automatically put node references. Software-node and graph helpers expose higher-level traversal over fwnode operations.

## Dependencies
Uses args, array sizing, bits, cleanup, fwnode, types, and utility macros. It references devices, DMA attributes, IRQs, graph endpoints, and I/O mappings.

## Integration Points
Driver probe code, firmware parsing, software-node augmentation, media/graph endpoints, PHY mode parsing, and device connection lookup all integrate here.

## Risks
Reference handling is central: breaking out of non-scoped child loops requires `fwnode_handle_put()`. Property entry macros encode storage inline or by pointer, so lifetime of pointed arrays matters.

## Test/Build Signals
Firmware-node unit tests, software-node registration tests, device-tree and ACPI driver probes, and compile checks for `_Generic` `dev_fwnode()` usage are relevant.
