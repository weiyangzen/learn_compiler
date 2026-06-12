# Research: sources/linux/drivers/usb/typec/altmodes/nvidia.c

## Purpose
This file implements a thin NVIDIA USB Type-C Alternate Mode driver for the NVIDIA VirtualLink SVID. Its behavior delegates to the DisplayPort Alternate Mode implementation.

## Important APIs/Data Structures
- `nvidia_altmode_probe()` checks `alt->svid` against `USB_TYPEC_NVIDIA_VLINK_SID` and calls `dp_altmode_probe()`.
- `nvidia_altmode_remove()` delegates cleanup to `dp_altmode_remove()` for the same SVID.
- `nvidia_typec_id[]` registers the NVIDIA SVID with the Type-C altmode bus.
- `nvidia_altmode_driver` provides Type-C driver registration.

## Control Flow
On probe, only the NVIDIA VirtualLink SVID is accepted; accepted devices are initialized by the DP driver. On remove, the same SVID check guards delegation to DP cleanup. Module registration is handled by `module_typec_altmode_driver()`.

## Dependencies
- Includes Type-C altmode and Type-C DP headers for SVID constants and altmode structures.
- Includes `displayport.h`, so it depends on `TYPEC_DP_ALTMODE`; Kconfig enforces that dependency.

## Integration Points
- Registered as `typec_nvidia` on the Type-C altmode bus.
- Reuses DisplayPort sysfs/state/VDM logic through exported DP probe/remove helpers.
- `altmodes/Kconfig` and Makefile build it only when DP support is enabled.

## Risks
- This driver assumes NVIDIA VirtualLink behavior is compatible with the DP altmode implementation.
- If a future NVIDIA SVID behavior diverges from DP, this delegation may be too narrow.
- Removing the Kconfig DP dependency would risk missing helper symbols or relying on stubs unexpectedly.

## Test/Build Signals
- Build with `CONFIG_TYPEC_NVIDIA_ALTMODE=m` should link with DisplayPort altmode support.
- Runtime signal is successful binding on `USB_TYPEC_NVIDIA_VLINK_SID` and DP-like negotiation through the delegated implementation.
