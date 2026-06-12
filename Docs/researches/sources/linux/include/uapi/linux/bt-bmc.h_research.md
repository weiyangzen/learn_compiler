# Research: sources/linux/include/uapi/linux/bt-bmc.h

## Purpose
This header defines the minimal ioctl ABI for a BT BMC device, exposing a userspace way to signal SMS Attention on a Baseboard Management Controller interface.

## Important APIs/data structures
`__BT_BMC_IOCTL_MAGIC` is the ioctl type value. `BT_BMC_IOCTL_SMS_ATN` is an `_IO` command with no payload that requests the SMS attention action.

## Control flow
There is no in-header execution. User space opens the relevant device and issues `ioctl(fd, BT_BMC_IOCTL_SMS_ATN)`; the driver handles the side effect.

## Dependencies
It includes `linux/ioctl.h` for `_IO`.

## Integration points
The header integrates with BMC management daemons or low-level test utilities that need to notify host firmware through the BT interface.

## Risks
The ABI is intentionally narrow, so callers get little structured feedback beyond ioctl success or errno. The ioctl number must remain stable because management software may hard-code it.

## Test/build signals
Build checks are simple inclusion and ioctl number generation tests. Runtime signals require a BT BMC device and should verify the ioctl is accepted and causes the expected SMS attention behavior without requiring a payload.
