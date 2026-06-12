# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_pci.c

## Purpose
Implements the PCI-config-space P-Unit mailbox transport for Intel Speed Select commands.

## Important APIs/Data Structures
`struct isst_if_device` stores the PCI device pointer. `isst_if_mbox_cmd()` writes `PUNIT_MAILBOX_DATA` and `PUNIT_MAILBOX_INTERFACE` config dwords and polls `PUNIT_MAILBOX_BUSY_BIT`. The registered callback processes `struct isst_if_mbox_cmd` instances.

## Control Flow
Probe enables the PCI device, stores private data, and registers the mailbox callback with the common SST device layer. IOCTL dispatch obtains the correct PCI function for the target CPU via `isst_if_get_pci_dev()`, validates command ranges, executes config-space mailbox transactions, returns response data for reads, and stores set commands for resume. Resume calls `isst_resume_common()` so saved settings are replayed.

## Dependencies
Uses PCI device matching for Intel config mailbox ids, PCI config read/write helpers, common SST registration and validation helpers, polling delays, and PM resume callbacks.

## Integration Points
Registers as `ISST_IF_DEV_MBOX`, sharing the same user-space mailbox interface as the MSR transport. The common code maps CPU/package/bus data to the correct PCI device.

## Risks
PCI device lookup can fail for unexpected topology. Firmware mailbox busy timeout maps to command failure. Multiple mailbox transports target the same common device type, so registration ordering and supported hardware matching matter.

## Test/Build Signals
Runtime signals include successful binding to mailbox PCI device ids, `/dev/isst_interface` mailbox ioctl success, and resume replay after system suspend. Build signals are PCI id and common callback prototype mismatches.
