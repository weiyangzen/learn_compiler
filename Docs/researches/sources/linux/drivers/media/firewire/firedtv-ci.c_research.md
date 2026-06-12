# Research: sources/linux/drivers/media/firewire/firedtv-ci.c

## Purpose
Implements DVB conditional-access device support for FireDTV CI-capable hardware. It maps Linux DVB CA ioctls to AV/C CI commands.

## Important APIs/Data Structures
- `fdtv_ca_register()` and `fdtv_ca_release()` manage the DVB CA device.
- `fdtv_ca_ioctl()` handles `CA_RESET`, `CA_GET_CAP`, `CA_GET_SLOT_INFO`, `CA_GET_MSG`, and `CA_SEND_MSG`.
- `fdtv_ca` describes the DVB device and file operations using `dvb_generic_ioctl`.
- Helper functions parse EN50221 tags and route APP_INFO, CA_INFO, CA_PMT, ENTER_MENU, and MMI operations.

## Control Flow
Registration reads tuner status and only registers the CA device when CI status indicates ready. Userspace ioctls enter `fdtv_ca_ioctl()`, which dispatches to AV/C helpers. `CA_SEND_MSG` records the last EN50221 tag so `CA_GET_MSG` can fetch the matching response or MMI data.

## Dependencies
Depends on Linux DVB CA headers, DVB device registration, firedtv AV/C helpers, and the shared `struct firedtv`.

## Integration Points
Called by `fdtv_dvb_register()` after frontend registration and by unregister cleanup. It uses `avc_tuner_status()` for readiness and `avc_ca_*` helpers for all CI transport.

## Risks
`ca_last_command` is global per device and has a comment questioning semaphore needs, so concurrent CA users can race. `fdtv_ca_release()` calls `dvb_unregister_device(fdtv->cadev)` without a local NULL guard. Poll always reports readable.

## Test/Build Signals
Build with `CONFIG_DVB_FIREDTV`. Runtime tests should cover no-CAM and ready-CAM registration, all supported CA ioctls, malformed CA PMT length rejection, MMI availability through tuner status, and unregister after failed CA registration.
