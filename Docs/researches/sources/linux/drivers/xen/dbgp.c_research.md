# Research: sources/linux/drivers/xen/dbgp.c

## Purpose
`dbgp.c` notifies Xen Dom0 about USB EHCI debug port reset preparation and completion. It lets Xen coordinate debug-port ownership around host controller reset.

## Important APIs/data structures
Exported functions are `xen_dbgp_reset_prep(struct usb_hcd *hcd)` and `xen_dbgp_external_startup(struct usb_hcd *hcd)`. Both call `xen_dbgp_op()`, which fills `struct physdev_dbgp_op` with operation type and optional PCI bus identity.

## Control flow
The helper returns immediately outside the Xen initial domain. In Dom0, it detects whether the HCD controller is a PCI device, fills segment/bus/devfn and `PHYSDEVOP_DBGP_BUS_PCI`, or marks the bus unknown. It then calls `HYPERVISOR_physdev_op(PHYSDEVOP_dbgp_op, &dbgp)` with either reset-prepare or reset-done operation.

## Dependencies
It depends on USB HCD structures, optional PCI device helpers, Xen domain detection, Xen physdev hypercalls, and debug-port operation constants.

## Integration points
EHCI debug-port code can call these hooks around reset. Symbols are exported unless early DBGP printk owns them directly.

## Risks
For non-PCI controllers Xen receives `PHYSDEVOP_DBGP_BUS_UNKNOWN`, which may limit useful coordination. Hypercall errors are returned to the caller but there is no local recovery. The helper assumes `hcd_to_bus(hcd)->controller` is valid under the caller's lifecycle.

## Test/build signals
Build with Xen Dom0 USB support and with/without PCI and `CONFIG_EARLY_PRINTK_DBGP`. Runtime tests should call reset prepare/done on PCI and non-PCI HCDs and verify Xen hypercall return handling.
