# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_cec.h

## Purpose
This header exposes the small MediaTek CEC/HPD interface used by the HDMI v1 driver. It provides callback registration and HPD status query prototypes without exposing the private MMIO state.

## Important APIs and Data Structures
The API consists of `mtk_cec_set_hpd_event(struct device *dev, void (*hotplug_event)(bool, struct device *), struct device *hdmi_dev)` and `mtk_cec_hpd_high(struct device *dev)`. It forward-declares `struct device` and includes Linux boolean types.

## Control Flow
Callers register an HPD callback and associated HDMI device pointer after obtaining the CEC platform device. They can query current HPD level with `mtk_cec_hpd_high()`. Actual interrupt dispatch and MMIO access are implemented in `mtk_cec.c`.

## Dependencies
The header depends only on `linux/types.h` and a valid `struct device` provided by the caller. The implementation depends on the platform driver having set `dev_get_drvdata()` to `struct mtk_cec`.

## Integration Points
This is the contract between `mtk_cec.c` and the MediaTek HDMI v1 code built under `CONFIG_DRM_MEDIATEK_HDMI`. Exported symbols are namespaced in the implementation, so module imports must match that namespace.

## Risks
There is no type-safe handle for the CEC device beyond `struct device *`; passing the wrong device will make `dev_get_drvdata()` invalid in the implementation. Callback lifetime and unregistration semantics are minimal, so HDMI teardown ordering matters.

## Test and Build Signals
Successful HDMI v1 builds validate the prototypes. Runtime validation is visible through HPD callback invocation and correct connector status when `mtk_cec_hpd_high()` is used.
