# Research: sources/linux/include/uapi/linux/ipmi_bmc.h

## Purpose
`ipmi_bmc.h` defines the minimal ioctl ABI for a BMC-side IPMI device interface, focused on SMS attention signaling and forced abort control.

## Important APIs/Data Structures
The header declares `__IPMI_BMC_IOCTL_MAGIC` and three ioctls: `IPMI_BMC_IOCTL_SET_SMS_ATN`, `IPMI_BMC_IOCTL_CLEAR_SMS_ATN`, and `IPMI_BMC_IOCTL_FORCE_ABORT`. No data structures are declared; all commands are `_IO` operations without payloads.

## Control Flow
User space opens the BMC-side device and issues one of the ioctls to set the SMS attention bit, clear it, or force-abort the current transaction. The control flow is command-only and does not define message transfer buffers in this header.

## Dependencies
The only dependency is `<linux/ioctl.h>` for `_IO` construction.

## Integration Points
This header integrates with IPMI BMC emulation or BMC-side drivers that need to signal host-side attention and recover stuck transactions. It complements, but does not replace, the richer host-side interface in `ipmi.h`.

## Risks
The ABI is intentionally small, so user-space code must not infer message semantics from it. Force abort is a recovery command and may disrupt an in-flight exchange. Device availability depends on the BMC-side driver implementation.

## Test/Build Signals
Build checks should confirm ioctl numbers compile. Runtime tests should verify that set/clear SMS attention change the observable device state and that force abort returns predictable status when no transaction is active and when one is active.
