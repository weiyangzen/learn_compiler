# Research: sources/linux/drivers/scsi/scsi_sas_internal.h

## Purpose

`scsi_sas_internal.h` defines the private container used by the SAS transport implementation to embed a generic SCSI transport template alongside SAS-specific function templates and attribute containers.

## Important APIs/data structures

- Attribute count constants: `SAS_HOST_ATTRS`, `SAS_PHY_ATTRS`, `SAS_PORT_ATTRS`, `SAS_RPORT_ATTRS`, `SAS_END_DEV_ATTRS`, and `SAS_EXPANDER_ATTRS`.
- `struct sas_internal`: embeds `struct scsi_transport_template t`, SAS function template pointers, fixed private `device_attribute` arrays, transport containers, and null-terminated attribute pointer arrays.
- `to_sas_internal(tmpl)`: container conversion from a transport template to `struct sas_internal`.

## Control flow

The header has no executable flow. It defines storage layout that lets SAS transport setup populate private attributes and containers while presenting the common `scsi_transport_template` interface to the SCSI core.

## Dependencies

The declarations assume availability of `struct scsi_transport_template`, `struct sas_function_template`, `struct sas_domain_function_template`, `struct device_attribute`, and `struct transport_container` from SAS and SCSI transport headers included by users of this internal header.

## Integration points

The key integration point is the embedded `scsi_transport_template`, which allows generic SCSI code to treat SAS as a transport while SAS-specific code recovers the enclosing object with `to_sas_internal()`. The null-terminated attribute pointer arrays are explicitly intended for sysfs integration.

## Risks

The fixed attribute counts must match the SAS transport code that fills the arrays. If a new attribute is added without increasing the matching count, memory can be overwritten or attributes can be silently omitted. The container macro is only safe for templates that are actually embedded in `struct sas_internal`.

## Test/build signals

Build failures around array bounds, missing struct declarations, or sysfs attribute registration are the primary signals. Runtime validation would be visible through complete SAS host, phy, port, remote port, end-device, and expander attributes in sysfs.
