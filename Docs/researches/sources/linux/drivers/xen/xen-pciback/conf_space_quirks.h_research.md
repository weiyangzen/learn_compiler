# Research: sources/linux/drivers/xen/xen-pciback/conf_space_quirks.h

## Purpose
This header declares the pciback config-space quirk infrastructure used to add or release device-specific virtual config fields.

## Important APIs and Data Structures
`struct xen_pcibk_config_quirk` stores a list node, `struct pci_device_id`, and the associated `struct pci_dev`. Declared APIs initialize and release per-device quirks, add quirk fields, free dynamically allocated fields, and test whether a config offset is already represented.

## Control Flow
The header has no executable flow. It defines the contract implemented by `conf_space_quirks.c` and consumed by config-space setup code.

## Dependencies
It depends on Linux PCI and list types and on `struct config_field` from `conf_space.h`, which must be visible to users that pass quirk fields.

## Integration Points
`conf_space.c` includes this header for duplicate checks and quirk initialization. Device-specific quirk providers can include it to register additional fields through pciback's virtual config-space list.

## Risks
The declaration of `xen_pcibk_config_quirks_add_field()` line-wraps the `struct config_field *field` parameter, so readability depends on consistent formatting. The header itself does not enforce field lifetime; callers must pair dynamic field allocation with `xen_pcibk_config_field_free()` or another `clean` callback.

## Test and Build Signals
Build signals are successful type checking between quirk users and the implementation. Runtime validation is through quirk field registration and release behavior in `conf_space_quirks.c`.
