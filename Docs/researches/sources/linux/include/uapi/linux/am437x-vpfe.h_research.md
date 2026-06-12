# Research: sources/linux/include/uapi/linux/am437x-vpfe.h

## Purpose
`am437x-vpfe.h` defines TI AM437x VPFE CCDC userspace configuration structures and a private V4L2 ioctl for raw capture pipeline tuning.

## Important APIs/Data Structures
Enums describe CCDC data size, sample length, sample line placement, and gamma width. Structures include `vpfe_ccdc_a_law`, `vpfe_ccdc_black_clamp`, `vpfe_ccdc_black_compensation`, and `vpfe_ccdc_config_params_raw`, which aggregates A-law, black clamp/compensation, fault pixel correction, data size, config parameters, and color space flags. `VIDIOC_AM437X_CCDC_CFG` is the private ioctl.

## Control Flow
V4L2 userspace configures capture format and then issues `VIDIOC_AM437X_CCDC_CFG` with raw CCDC parameters before streaming. The driver applies clamp, gamma, sample, and raw sensor-specific settings.

## Dependencies
The header includes `linux/videodev2.h` for V4L2 ioctl encoding and video types.

## Integration Points
It integrates AM437x camera capture applications, V4L2 subdevice configuration, and the VPFE driver.

## Risks
Invalid raw sensor parameters can produce unusable frames or hardware misconfiguration. Private V4L2 ioctls are less portable than generic controls.

## Test/Build Signals
Signals include V4L2 application compilation, ioctl structure-size checks, media-controller pipeline tests, and capture tests that verify raw image output after clamp/gamma changes.
