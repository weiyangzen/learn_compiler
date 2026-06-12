# Research: sources/linux/drivers/pps/pps.c

## Purpose
This file implements the LinuxPPS core character-device and class infrastructure. It registers `/dev/ppsN` devices, handles RFC 2783-style PPS ioctls, supports polling/fasync, and provides lookup by source ID or cookie.

## Important APIs/Data Structures
`pps_class` defines class `pps` and sysfs groups from `sysfs.c`. `pps_idr` and `pps_idr_lock` manage source IDs. `pps_cdev_fops` implements poll, fasync, ioctl, compat ioctl, open, and release. Exported functions are `pps_register_cdev()`, `pps_unregister_cdev()`, and `pps_lookup_dev()`. Important ioctl commands include `PPS_GETPARAMS`, `PPS_SETPARAMS`, `PPS_GETCAP`, `PPS_FETCH`, and `PPS_KC_BIND`.

## Control Flow
Subsystem init registers the class and allocates a dynamic char-device major for up to `PPS_MAX_SOURCES`. `pps_register_cdev()` allocates an ID, initializes the class device, registers it, and holds a device reference. Open resolves the minor through the IDR and stores the PPS device in file private data. `PPS_FETCH` optionally waits for a new event or timeout, then copies timestamp and sequence data to userspace. `PPS_SETPARAMS` validates capabilities and updates source parameters under the device lock. `PPS_KC_BIND` validates privileged binding args and calls the kernel-consumer hook. Unregister destroys the device and removes its IDR entry.

## Dependencies
The core depends on character devices, class registration, IDR, mutexes, poll/fasync, user-copy helpers, capability checks, compat ioctl structures, PPS kernel/UAPI types, and the kernel-consumer hooks in `kc.h`.

## Integration Points
`kapi.c` calls the registration functions for source drivers. PPS clients use `pps_register_source()` rather than this lower-level file directly. Userspace interacts through `/dev/ppsN`, `/sys/class/pps/ppsN`, poll, SIGIO, and ioctls.

## Risks
`pps_cdev_pps_fetch()` converts timeout seconds to ticks with multiplication by `HZ`, so very large user-supplied timeouts can be sensitive to integer limits. `PPS_SETPARAMS` requires capture assert or clear and rejects unsupported mode bits, so client capability masks must be accurate. `pps_lookup_dev()` returns a pointer under RCU without taking a reference, relying on documented lifetime constraints around `pps_unregister_cdev()`.

## Test/Build Signals
Runtime signals include `LinuxPPS API ver. ... registered`, successful class and char major registration, creation of `/dev/ppsN`, working `PPS_FETCH` blocking/poll behavior, and compat ioctl coverage on compat-enabled builds.
