# Research: sources/linux/drivers/usb/host/ehci-sysfs.c

## Purpose
`ehci-sysfs.c` adds EHCI-specific sysfs attributes to expose and modify companion-port ownership and the maximum periodic bandwidth per microframe. It is included as part of `ehci-hcd.c`, not built as a standalone module.

## Important APIs/Data Structures
- `companion_show()` lists ports currently dedicated to a companion controller by reading `ehci->companion_ports`.
- `companion_store()` parses `portnum` or `-portnum`, updates `ehci->companion_ports`, and calls `set_owner()` to change hardware port ownership.
- `uframe_periodic_max_show()` exposes `ehci->uframe_periodic_max`.
- `uframe_periodic_max_store()` validates a requested limit, checks existing `ehci->bandwidth[]` under `ehci->lock`, warns for non-standard values, and updates the limit.
- `create_sysfs_files()` and `remove_sysfs_files()` add/remove the attributes, skipping `companion` when the controller has integrated TT behavior.

## Control Flow
During EHCI core initialization, `create_sysfs_files()` creates the companion attribute unless `ehci_is_TDI(ehci)` and always creates `uframe_periodic_max`. Reads format current state into sysfs buffers. Companion writes parse signed port numbers, range-check against `HCS_N_PORTS(ehci->hcs_params)`, update the companion bitset, and hand port ownership to companion or EHCI. Periodic-max writes parse an unsigned integer, reject values below 100 or at/above 125 usec, lock the controller, reject decreases below already allocated bandwidth, then store the new limit.

## Dependencies
The file depends on EHCI core state (`struct ehci_hcd`, `hcs_params`, bandwidth arrays, spinlock), root-hub ownership helpers such as `set_owner()`, Linux sysfs device attribute APIs, and EHCI TT detection from `ehci.h`.

## Integration Points
The attributes are attached to `ehci_to_hcd(ehci)->self.controller`. Companion ownership changes interact with root-hub port control and companion OHCI/UHCI handoff. Bandwidth changes affect subsequent periodic scheduling in `ehci-sched.c`, which checks `ehci->uframe_periodic_max` before allocating interrupt or isochronous slots.

## Risks
Companion writes directly alter port ownership and can disconnect or reroute devices if used incorrectly. `uframe_periodic_max_store()` only checks current aggregate allocated microframe usage, not future scheduling fairness. Decreasing the limit races are prevented with `ehci->lock`, but userspace can still choose non-standard values between 100 and 124 usec and receive only a warning. The companion attribute is intentionally absent for integrated-TT controllers.

## Test/Build Signals
Build signals include EHCI sysfs support through the main EHCI compilation unit. Runtime validation includes expected sysfs files under the controller device, correct companion port list formatting, valid and invalid companion writes, rejection of bandwidth limits outside `[100, 124]`, rejection of decreases below current allocation, and successful removal of attributes during HCD teardown.
