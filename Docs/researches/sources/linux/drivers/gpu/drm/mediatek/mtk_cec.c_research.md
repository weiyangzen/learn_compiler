# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_cec.c

## Purpose
This file implements the MediaTek HDMI CEC/HPD companion driver for v1 HDMI support. Its practical role in this subset is hotplug detection: it reads HPD status, configures CEC/32 kHz interrupt bits, and invokes an HDMI callback when the hotplug state changes.

## Important APIs and Data Structures
`struct mtk_cec` stores MMIO registers, clock, IRQ, cached HPD state, callback pointer, HDMI device pointer, and a spinlock. Exported namespace APIs are `mtk_cec_set_hpd_event()` and `mtk_cec_hpd_high()`. The platform driver is `mtk_cec_driver`, also registered with `module_platform_driver()`.

## Control Flow
Probe allocates state, maps registers, gets the clock and IRQ, requests a threaded shared low-triggered IRQ, enables the clock, initializes hotplug IRQ control, and enables HPD/PORD interrupt bits. The IRQ thread clears pending hotplug state, reads current HPD using `mtk_cec_hpd_high()`, compares it with cached `cec->hpd`, and calls the registered callback on transitions. Remove disables HPD IRQs and turns off the clock.

## Dependencies
The driver depends on platform devices, MMIO, clocks, threaded IRQs, OF matching, and local `mtk_cec.h`. It includes `mtk_drm_drv.h` for MediaTek DRM context but primarily serves HDMI hotplug integration.

## Integration Points
The HDMI v1 driver can call `mtk_cec_set_hpd_event()` to receive hotplug notifications and `mtk_cec_hpd_high()` to query initial or current connector state. The exported symbols use namespace `DRM_MTK_HDMI_V1`.

## Risks
Callback and HDMI device pointers are protected by a spinlock on set/read, but the callback executes outside the lock, so lifetime ownership must be guaranteed by the HDMI driver. IRQ clearing toggles several hardware bits with short sleeps; incorrect sequencing could miss or repeat HPD events. The driver handles HPD/PORD rather than full CEC messaging despite the CEC naming.

## Test and Build Signals
Build signals come from `CONFIG_DRM_MEDIATEK_HDMI`. Runtime signals include successful probe on `mediatek,mt8173-cec`, enabled CEC clock, IRQ registration, HPD changes triggering HDMI callback, and connector hotplug behavior during plug/unplug tests.
