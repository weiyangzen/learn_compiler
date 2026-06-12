# Research: sources/linux/drivers/usb/cdns3/cdns3-plat.c

## Purpose
This file is the generic platform driver for the Cadence CDNS3 dual-role controller. It acquires common host, device, and OTG resources, initializes PHYs, registers the shared Cadence DRD core, and handles runtime/system power management.

## Important APIs and Data Structures
The main entry points are `cdns3_plat_probe()` and `cdns3_plat_remove()`, plus PM callbacks in `cdns3_pm_ops`. It allocates and initializes `struct cdns`, fills `xhci_res`, `dev_irq`, `dev_regs`, `otg_irq`, `otg_res`, `wakeup_irq`, USB2/USB3 PHY handles, `phyrst_a_enable`, platform data, and `gadget_init`.

## Control Flow
Probe retrieves named IRQ and memory resources for host, peripheral, and OTG, maps device registers, optionally records a wakeup IRQ, initializes and powers USB2/USB3 PHYs, installs `cdns3_gadget_init`, calls `cdns_init()`, marks the device wake-capable, and configures runtime PM/autosuspend. Remove forces runtime resume, disables PM, removes the Cadence core, powers off PHYs, and exits PHYs. Runtime/system suspend calls optional platform suspend hooks, powers off PHYs, marks low-power state, and may enable wake IRQs; resume reinitializes PHYs after power loss, powers them on, resumes the Cadence core, and re-enables wake IRQ handling.

## Dependencies
The file depends on platform-resource naming, PHY framework, runtime PM, system sleep PM, IRQ trigger metadata, device properties, and shared Cadence `core.h`, `drd.h`, and `gadget-export.h`.

## Integration Points
It is the child target populated by SoC glue layers and the PCI wrapper. It registers the gadget role through `cdns3_gadget_init()` and host/DRD behavior through `cdns_init()`. Platform glue can pass quirks and a `platform_suspend` callback through `struct cdns3_platform_data`.

## Risks
Resource names must match the provider exactly. PHY init/power sequencing has multiple unwind paths. Runtime PM is forbidden by default unless platform data allows it, so glue-layer quirks materially change behavior. Suspend/resume must coordinate `cdns->in_lpm`, PHY power, `cdns_suspend()`/`cdns_resume()`, wake IRQ state, and possible power loss.

## Test and Build Signals
Build coverage requires `USB_CDNS3`. Runtime signals include successful probe with named `host`, `peripheral`, `otg`, `xhci`, and `dev` resources, PHY init and power-on, host and gadget role availability, runtime autosuspend/resume without lost interrupts, wakeup IRQ behavior when enabled, and clean removal with PHY shutdown.
