# Research: sources/linux/include/uapi/linux/ivtv.h

## Purpose
`ivtv.h` defines private V4L2 ioctl payloads for IVTV MPEG capture/output devices. It exposes codec initialization, GPIO access, passthrough mode, decoder command, and frame-sync controls for user-space applications.

## Important APIs/Data Structures
Structures include `ivtv_ioctl_codec`, `ivtv_ioctl_fwapi`, `ivtv_ioctl_dma_host_to_ivtv_args`, and `ivtv_ioctl_passthrough_mode`. The ioctl macros are based on `BASE_VIDIOC_PRIVATE` and include commands such as `IVTV_IOC_CODEC`, `IVTV_IOC_G_CODEC`, `IVTV_IOC_S_CODEC`, `IVTV_IOC_FWAPI`, `IVTV_IOC_G_SPEED`, `IVTV_IOC_S_SPEED`, GPIO get/set/direction controls, passthrough mode, decoder command, and frame sync.

## Control Flow
Applications open the IVTV video device and issue private ioctls to inspect or change codec parameters, send firmware API commands, manipulate GPIO state, or control decoder/output behavior. The driver interprets the command payload and returns updated fields for read/write ioctls.

## Dependencies
The header includes Linux integer types and V4L2 ioctl definitions through the surrounding UAPI include environment. It relies on `BASE_VIDIOC_PRIVATE`.

## Integration Points
It integrates with IVTV V4L2 drivers, MPEG encoder/decoder firmware control, capture applications, and legacy TV-card utilities.

## Risks
These are device-private controls, so portability outside IVTV hardware is low. Firmware command arguments and GPIO lines are hardware-specific, and misuse can leave capture/output state inconsistent.

## Test/Build Signals
Build tests should compile against V4L2 headers and ensure private ioctl numbers resolve. Runtime tests should query codec state, perform no-op or read-only firmware queries where possible, and verify unsupported hardware returns expected ioctl errors.
