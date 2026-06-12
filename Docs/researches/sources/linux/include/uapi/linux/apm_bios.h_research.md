# Research: sources/linux/include/uapi/linux/apm_bios.h

## Purpose
`apm_bios.h` defines the legacy Advanced Power Management BIOS userspace ABI for power states, events, device identifiers, capabilities, and standby/suspend ioctls.

## Important APIs/Data Structures
`apm_event_t` and `apm_eventinfo_t` represent APM events. `struct apm_bios_info` reports BIOS version, flags, entry points, segment values, lengths, and supported capabilities. Constants define system/device states, event codes, BIOS return codes, device classes, battery count, capability bits, and ioctls `APM_IOC_STANDBY` and `APM_IOC_SUSPEND`.

## Control Flow
Userspace opens the APM device, reads event/status information from the driver, interprets event codes, and may issue standby or suspend ioctls. The kernel mediates the underlying BIOS calls.

## Dependencies
The header includes `linux/types.h` and `linux/ioctl.h`.

## Integration Points
It integrates old power-management daemons and tools with x86 APM BIOS support.

## Risks
APM is obsolete and platform-specific. BIOS return codes are not errno values, and suspend/standby operations can have system-wide side effects. Capability bits must be checked before assuming resume behavior.

## Test/Build Signals
Signals include UAPI compilation, ioctl-number compatibility, legacy tool builds, and platform/emulator tests for event delivery and standby/suspend command behavior.
