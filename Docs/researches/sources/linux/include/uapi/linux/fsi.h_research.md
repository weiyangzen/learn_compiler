# Research: sources/linux/include/uapi/linux/fsi.h

## Purpose
This header defines userspace ioctl ABIs for FSI-attached SCOM raw access and SBEFIFO timeout control, primarily for POWER service/debug tooling.

## Important APIs/Data Structures
`struct scom_access` carries SCOM address, data, write mask, interface errors, and PIB status. Error constants include `SCOM_INTF_ERR_*` and `SCOM_PIB_*`. Ioctls include `FSI_SCOM_CHECK`, `FSI_SCOM_READ`, `FSI_SCOM_WRITE`, `FSI_SCOM_RESET`, `FSI_SBEFIFO_CMD_TIMEOUT_SECONDS`, and `FSI_SBEFIFO_READ_TIMEOUT_SECONDS`.

## Control Flow
Userspace opens `/dev/scom` or `/dev/sbefifo*`, issues check/read/write/reset or timeout ioctls, and interprets both Linux errno and raw hardware status fields.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`.

## Integration Points
It integrates with FSI bus drivers, SCOM engines, SBEFIFO drivers, secure-boot protections, and low-level platform service tools.

## Risks
Raw SCOM access exposes hardware status directly and can fail with future interface error bits that callers must treat as errors. Timeout values have documented min/max behavior that the driver must enforce.

## Test/Build Signals
Signals include FSI driver builds, ioctl validation tests, SCOM read/write/reset tests on supported hardware or mocks, and timeout boundary tests.
