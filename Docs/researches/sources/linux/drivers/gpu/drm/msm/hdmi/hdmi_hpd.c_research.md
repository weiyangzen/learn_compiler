# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_hpd.c

## Purpose
Implements HDMI hotplug-detect handling for the msm HDMI bridge. It powers the block for HPD sensing, resets and enables the PHY path for detection, handles HPD interrupts, and reports connector status using either the HDMI HPD status register or an optional GPIO.

## Important APIs and Data Structures
The external APIs are `msm_hdmi_hpd_enable()`, `msm_hdmi_hpd_disable()`, `msm_hdmi_hpd_irq()`, and `msm_hdmi_bridge_detect()`. Local helpers include `msm_hdmi_phy_reset()`, `detect_reg()`, and `detect_gpio()`. The code operates on `struct hdmi_bridge` and `struct hdmi`, using `hpd_gpiod`, `hpd_enabled`, `state_mutex`, `reg_lock`, and `workq`.

## Control Flow
Enable drives the HPD GPIO high if present, resumes runtime PM, temporarily disables HDMI mode, resets PHY/PLL reset bits according to hardware polarity, re-enables mode, programs the reference timer, enables connect interrupts, sets debounce timeout, and toggles the HPD circuit. Disable clears HPD interrupts, marks HPD disabled under `state_mutex`, restores the mode according to `power_on`, and drops runtime PM. IRQ handling reads status/control, acknowledges and temporarily reprograms edge sense, then queues bridge HPD work. Detection reads the register directly when no GPIO exists, otherwise retries up to 20 times until GPIO and register agree, preferring GPIO on disagreement.

## Dependencies
Depends on DRM bridge/connector types, runtime PM, GPIO descriptor APIs, delay helpers, `msm_hdmi_set_mode()`, HDMI MMIO helpers, and register definitions from `hdmi.h`. It also relies on the bridge's `hpd_work` being initialized elsewhere in HDMI modeset setup.

## Integration Points
This file connects HDMI HPD hardware to DRM connector detection and bridge hotplug handling. It coordinates with PHY setup through reset sequencing, with HDMI power state through `msm_hdmi_set_mode()`, and with the driver workqueue by scheduling `hpd_work` after interrupts.

## Risks
HPD enable has an early `WARN_ON(ret)` path after setting the GPIO that does not undo the GPIO if runtime resume fails. Register and GPIO disagreement can mask controller status problems because GPIO is trusted. HPD IRQ handling disables/acks and then reenables edge selection based on current cable status; wrong polarity or stale status can suppress future hotplug events. Reset timing is hard-coded with a 100 ms sleep.

## Test and Build Signals
Build coverage depends on `CONFIG_DRM_MSM_HDMI` and GPIO/runtime PM support. Runtime validation should cover plug/unplug IRQs, detection without HPD GPIO, detection with GPIO/register disagreement, runtime suspend/resume around HPD enable/disable, and bridge hotplug work execution.
