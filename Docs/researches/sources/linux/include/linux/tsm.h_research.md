# Research: sources/linux/include/linux/tsm.h

## Purpose
This header declares the Trusted Security Module report interface used to generate attestation reports and register TSM devices.

## Important APIs/data structures
- `struct tsm_report_desc` describes report input options such as privilege level, input blob, and service provider fields.
- `struct tsm_report` stores a descriptor plus generated provider, auxiliary, and output blobs.
- `enum tsm_attr_index` and `enum tsm_bin_attr_index` enumerate text and binary report attributes.
- `struct tsm_report_ops` supplies report generation and attribute-visibility callbacks.
- `struct tsm_dev` wraps a device object and PCI TSM operations.

## Control flow
A provider registers `tsm_report_ops`, users configure report attributes, the core calls `report_new()` to generate report blobs, and providers unregister when unavailable. Device-oriented users register and find `struct tsm_dev` instances for PCI TSM support.

## Dependencies
The header includes sizes, types, UUID, and device headers, and forward-declares PCI TSM operations.

## Integration points
It integrates confidential-computing attestation providers, sysfs report attributes, binary report blobs, device model registration, and PCI TSM backends.

## Risks
Input and output blob size limits are ABI constraints. Attribute visibility must match provider capability. Report generation handles security evidence, so stale descriptors or wrong privilege levels can produce misleading attestations.

## Test/build signals
Signals include provider registration/unregistration, report creation with maximum-size blobs, visibility filtering, TSM device registration/find/unregister, and sysfs binary attribute reads.
