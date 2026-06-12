# Research: sources/linux/include/linux/sed-opal.h

## Purpose
This header declares the kernel block-layer interface for TCG Opal self-encrypting drive support. It defines Opal device lifecycle helpers, ioctl dispatch, suspend unlock handling, and command identification.

## Important APIs/Data Structures
`struct opal_dev` is opaque to callers. `sec_send_recv` is the transport callback type used to send or receive security protocol payloads. With `CONFIG_BLK_SED_OPAL`, APIs include `init_opal_dev()`, `free_opal_dev()`, `opal_unlock_from_suspend()`, `sed_ioctl()`, and `is_sed_ioctl()`. Key names `OPAL_AUTH_KEY` and `OPAL_AUTH_KEY_PREV` identify boot PIN storage. `is_sed_ioctl()` recognizes all supported `IOC_OPAL_*` commands.

## Control Flow
A block driver initializes an Opal context with device data and a `sec_send_recv` callback. User ioctls are checked with `is_sed_ioctl()` and handled by `sed_ioctl()`. Suspend/resume paths may call `opal_unlock_from_suspend()`. When Opal support is disabled, lifecycle helpers are stubs and ioctl recognition returns false.

## Dependencies
The file includes `uapi/linux/sed-opal.h`, `linux/compiler_types.h`, and `linux/types.h`. Behavior is gated by `CONFIG_BLK_SED_OPAL`.

## Integration Points
It connects block device drivers, user-space Opal ioctls, trusted key storage names, and the device's security send/receive transport.

## Risks
The ioctl list must stay synchronized with the uapi command set. The transport callback handles sensitive authentication and device-management payloads, so buffer length, direction, and error handling are security-sensitive. Disabled-build `sed_ioctl()` returns `0`, so callers should normally gate dispatch with `is_sed_ioctl()`.

## Test/Build Signals
Build coverage should include Opal-enabled and disabled block configurations. Runtime signals include successful Opal discovery, ioctl command handling, suspend unlock behavior, and correct rejection of non-Opal ioctls.
