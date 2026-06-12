# Research: sources/linux/drivers/usb/dwc3/core.c

## Purpose
`core.c` is the central DesignWare USB3/DWC_usb31/DWC_usb32 controller driver. It validates the IP block, maps the DWC3 register window, reads hardware parameters, handles clocks/resets/PHYs/ULPI/event buffers, selects host/device/OTG operating mode, and exposes the shared probe/remove and PM entry points used by plain platform devices and several flattened glue drivers.

## Important APIs/Data Structures
The file operates primarily on `struct dwc3`, `struct dwc3_probe_data`, `struct dwc3_event_buffer`, `struct dwc3_hwparams`, and endpoint-facing `struct dwc3_ep`. Exported APIs include `dwc3_core_probe()`, `dwc3_core_remove()`, `dwc3_core_init()`, `dwc3_core_exit()`, `dwc3_set_prtcap()`, `dwc3_set_mode()`, `dwc3_enable_susphy()`, `dwc3_core_soft_reset()`, event-buffer setup/cleanup, runtime PM helpers, and system PM helpers. Internal helpers parse firmware properties, configure global control and threshold registers, initialize PHYs and clocks, select role mode, and query xHCI extended capabilities for multiport host-only controllers.

## Control Flow
The default `dwc3_probe()` allocates `struct dwc3`, fetches the memory resource, fills `struct dwc3_probe_data`, and calls `dwc3_core_probe()`. `dwc3_core_probe()` reserves only the DWC3 global/device/OTG register area, handles Realtek register-offset special casing, reads properties and software properties, gets optional power supply, clocks, and resets, validates the core ID, caches hardware parameters, sets DMA masks, detects host port counts, initializes locks and runtime PM, allocates event buffers, obtains extcon state, validates `dr_mode`, initializes the core, enables debugfs, and starts host, gadget, or DRD mode unless the caller asked to skip mode init.

`dwc3_core_init()` performs PHY register setup, ULPI discovery, PHY lookup, PHY init, device-side soft reset, GUID stamping, global-control workarounds, power-down clock scale, frame/reference clock adjustment, burst and SoC bus programming, PHY power-on, event-buffer programming, and IP-revision-specific workarounds. Role switching is queued through `dwc3_set_mode()` onto `system_freezable_wq`; `__dwc3_set_mode()` tears down the current role, may issue a core soft reset, changes `GCTL.PrtCapDir`, then initializes host, gadget, or OTG.

## Dependencies
This file depends on Linux platform, PM runtime, reset, clock, PHY, USB PHY, extcon, power-supply, DMA, OF/ACPI, and xHCI extended-capability APIs. It calls into local DWC3 modules through `core.h`, `gadget.h`, `glue.h`, `io.h`, and `debug.h`: host init/exit, gadget init/exit and PM, DRD/OTG init/exit/update, ULPI init/exit, and debugfs setup/teardown.

## Integration Points
Glue drivers can call `dwc3_core_probe()` directly with embedded `struct dwc3`, `ignore_clocks_and_resets`, `skip_core_init_mode`, and property overrides. `struct dwc3_glue_ops` callbacks are invoked before role changes and run/stop transitions. Host mode integrates by creating xHCI resources; gadget mode uses event buffers, endpoint state, and gadget callbacks; DRD mode integrates with `drd.c` through workqueue role changes, extcon, OTG IRQ, or role switch. PM exports allow glue drivers to sequence wrapper clocks/resets around common DWC3 suspend/resume.

## Risks
The initialization sequence is order-sensitive: clocks, reset deassertion, PHY setup, ULPI readiness, soft reset, event buffers, and role init must remain aligned with hardware requirements. Runtime PM and role switching share state protected by `dwc->mutex` and `dwc->lock`; missed locking can race debugfs, extcon, OTG IRQs, or system suspend. Many firmware properties directly toggle hardware workarounds, so property parsing mistakes can regress specific SoCs. Event-buffer cleanup avoids touching registers unless the device controller halted, which signals that some platforms can fault on late register access. Multiport detection depends on xHCI capability layout and is limited to host-only controllers.

## Test/Build Signals
Build coverage requires `CONFIG_USB_DWC3`, with combinations of host, gadget, dual-role, ULPI, OF, ACPI, PM, and debugfs options. Useful runtime signals include successful probe without "not a DesignWare USB3 DRD Core", correct `dr_mode` warnings, no PHY/clock/reset probe deferrals, debugfs `regdump` availability, xHCI child creation in host mode, UDC registration in gadget mode, and clean suspend/resume/runtime autosuspend without stuck `DCTL.CSFTRST` or stale event-buffer state.
