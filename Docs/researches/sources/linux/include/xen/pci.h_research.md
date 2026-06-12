# Research: sources/linux/include/xen/pci.h

## Purpose
`pci.h` declares Linux Xen PCI helper functions for Dom0 device reset and domain-owner tracking, with stubs for non-Dom0 builds.

## Important APIs/data structures
- `xen_reset_device(const struct pci_dev *dev)` notifies or coordinates a Xen-side reset for a PCI device.
- `xen_find_device_domain_owner()`, `xen_register_device_domain_owner()`, and `xen_unregister_device_domain_owner()` manage association between a PCI device and owning Xen domain.
- Non-`CONFIG_XEN_DOM0` inline stubs return `-1`.

## Control flow
Dom0-capable builds call real helper implementations from PCI or passthrough paths. Non-Dom0 builds compile the same call sites but receive immediate failure from the inline stubs.

## Dependencies
The declarations depend on `struct pci_dev` being known to callers and on `CONFIG_XEN_DOM0` selecting real implementations elsewhere.

## Integration points
This header bridges Linux PCI management with Xen physical-device and passthrough logic. It is relevant for device assignment, reset flows, and ownership bookkeeping for domains using PCI devices.

## Risks
The stub return value is generic `-1`, not a specific errno, so callers must not assume detailed failure cause in non-Dom0 builds. Ownership tracking must stay synchronized with actual device assignment to avoid reset or isolation mistakes.

## Test/build signals
Build signals are successful compilation in both Dom0 and non-Dom0 configs. Runtime signals include successful PCI reset and correct owner lookup/register/unregister behavior in Xen Dom0.
