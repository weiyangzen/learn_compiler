# Research: sources/linux/drivers/s390/char/hmcdrv_dev.h

## Purpose
`hmcdrv_dev.h` declares the misc character-device lifecycle for the HMC drive driver.

## Important APIs/Data Structures
The header exposes `hmcdrv_dev_init()` and `hmcdrv_dev_exit()`. It intentionally hides the miscdevice structure and file-operation details inside `hmcdrv_dev.c`.

## Control Flow
The header has no runtime flow. The intended sequence is module startup calling `hmcdrv_dev_init()` to register `/dev/hmcdrv`, followed by module teardown calling `hmcdrv_dev_exit()` to deregister it.

## Dependencies
The header has no explicit includes and keeps the interface minimal. Implementation depends on miscdevice and HMC FTP internals, but callers only need the two lifecycle declarations.

## Integration Points
The HMC drive module wrapper includes this header to publish or remove the userspace device. `hmcdrv_dev.c` provides the definitions.

## Risks
The minimal interface leaves error handling entirely to the caller of `hmcdrv_dev_init()`. If module startup grows additional resources, init/exit ordering must still balance device visibility with backend readiness.

## Test/Build Signals
Build validation is successful HMC drive module linkage. Runtime signals are creation and removal of the misc device and correct failure handling if registration cannot complete.
