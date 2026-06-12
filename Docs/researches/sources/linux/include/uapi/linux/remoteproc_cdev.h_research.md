# Research: sources/linux/include/uapi/linux/remoteproc_cdev.h

## Purpose
Defines remoteproc character-device ioctls for shutdown-on-release behavior.

## Important APIs/Data Structures
Exports `RPROC_MAGIC`, `RPROC_SET_SHUTDOWN_ON_RELEASE`, and `RPROC_GET_SHUTDOWN_ON_RELEASE`, both using `__s32` payloads.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 2 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_UAPI_REMOTEPROC_CDEV_H_`, `RPROC_MAGIC`, `RPROC_SET_SHUTDOWN_ON_RELEASE`, `RPROC_GET_SHUTDOWN_ON_RELEASE`.

## Control Flow
Userspace opens a remoteproc cdev, sets whether releasing the fd should shut down the remote processor, and can query the current setting.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`. Direct includes: `linux/ioctl.h`, `linux/types.h`. Include guard: `_UAPI_REMOTEPROC_CDEV_H_`. Representative ioctl commands: `RPROC_SET_SHUTDOWN_ON_RELEASE`, `RPROC_GET_SHUTDOWN_ON_RELEASE`.

## Integration Points
Used by remote processor management tools, remoteproc cdev driver code, and systems coordinating firmware lifecycle with file-descriptor ownership.

## Risks
The setting changes lifecycle behavior for remote processors. Signed payload validation and per-open versus device-global semantics must remain consistent with the driver.

## Test/Build Signals
Signals include remoteproc cdev build coverage, ioctl compile tests, get/set round trips, release-behavior tests with a test remoteproc, and invalid-value rejection.
