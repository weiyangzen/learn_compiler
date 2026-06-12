# Research: sources/linux/drivers/usb/misc/qcom_eud.c

## Purpose
This file implements the Qualcomm Embedded USB Debugger platform driver. It enables or disables EUD hardware, manages USB role switching during attach/detach events, and pets EUD safe-mode detection through MMIO and SCM-controlled registers.

## Important APIs/data structures
`struct eud_chip` stores the device, USB role switch, mapped EUD register base, physical mode-manager address, IRQ, enable state, and USB attach state. Important functions include `enable_eud()`, `disable_eud()`, `enable_show()`, `enable_store()`, `usb_attach_detach()`, `pet_eud()`, IRQ handlers, `eud_probe()`, and `eud_remove()`.

The sysfs attribute `enable` controls whether EUD is active. Register constants define interrupt masks/status, control output, VBUS interrupt clear, EUD enable, attach-detect, and SCM-controlled enable bits.

## Control flow
Probe obtains a USB role switch, maps the main MMIO resource, records the second memory resource as the mode-manager physical base, requests a threaded IRQ, enables IRQ wake, and stores driver data. Writing true to `enable` uses SCM to set the mode-manager EUD bit, enables EUD and interrupts in MMIO, and switches USB role to device. Writing false disables the SCM bit and EUD MMIO enable.

The top-half IRQ reads interrupt status. VBUS events update `usb_attached` and wake the thread. Safe-mode events call `pet_eud()` immediately. The threaded handler switches USB role to device or host based on attach state, then toggles the VBUS interrupt clear register.

## Dependencies
The file depends on platform-driver APIs, MMIO accessors, threaded IRQs, wake IRQ support, USB role switch APIs, sysfs attributes, polling helpers, and Qualcomm SCM firmware calls.

## Integration points
Device-tree binding uses compatible `qcom,eud` with two memory resources and one IRQ. The driver integrates with the system USB role switch to force device mode while EUD is enabled and to restore host role on detach. It also requires firmware support for `qcom_scm_io_writel()`.

## Risks
The sysfs `enable` store updates `chip->enabled` on enable success but does not clear it on disable success, so state reporting/removal behavior should be reviewed before relying on it. SCM write failures leave hardware state partially updated only if they occur after other effects; enable has cleanup but disable is simple. IRQ handling depends on exact register semantics for VBUS and safe-mode bits. `device_init_wakeup(false)` is called on remove without a matching explicit init in probe.

## Test/build signals
Build signals include OF match, sysfs attribute groups, and `module_platform_driver()`. Runtime signals include successful role-switch acquisition, MMIO mapping, SCM writes, sysfs enable/disable behavior, IRQ wake registration, role changes on VBUS attach/detach, safe-mode pet sequencing, and clean removal with EUD disabled.
