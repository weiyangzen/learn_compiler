# Research: sources/linux/drivers/usb/dwc3/dwc3-imx8mp.c

## Purpose
`dwc3-imx8mp.c` is the NXP i.MX8MP DWC3 glue driver. It programs i.MX wrapper and wakeup registers, supplies xHCI software-node quirks, populates the `snps,dwc3` child, and coordinates runtime/system suspend wake behavior for host and device roles.

## Important APIs/data structures
`struct dwc3_imx8mp` stores the parent device, child DWC3 platform device, HSIO and glue MMIO bases, two clocks, wake IRQ, and suspend/wakeup state. `imx8mp_configure_glue()` applies DT properties for permanent attachment, port power control, over-current polarity, and power polarity. `dwc3_imx8mp_wakeup_enable()` and `dwc3_imx8mp_wakeup_disable()` program `USB_WAKEUP_CTRL`. `dwc3_imx_glue_ops` supplies `pre_set_role` to the DWC3 core.

## Control flow
Probe maps the HSIO block and optional glue resource, enables `hsio` and `suspend` clocks, finds the `snps,dwc3` child node, configures glue registers, enables runtime PM, attaches software-node xHCI quirks, populates the child, retrieves its `struct dwc3`, installs glue ops, adjusts autosuspend for host-only mode, requests the wake IRQ, and marks the wrapper wake-capable. The IRQ only acts while suspended: it disables itself, records `wakeup_pending`, and resumes either xHCI host or DWC3 device state. System suspend enables wake sources and disables clocks according to wake policy; resume restores clocks, disables wake, reprograms glue state, resolves pending wake bookkeeping, and re-enables the IRQ. Runtime PM uses the same wrapper suspend/resume helpers with auto-suspend messages.

## Dependencies
Depends on platform/OF child population, runtime PM, common clock framework, IRQ handling, MMIO accessors, software nodes, and DWC3 internal `struct dwc3`/`dwc3_glue_ops` from `core.h`.

## Integration points
The compatible string is `fsl,imx8mp-dwc3`. The driver is a parent wrapper for a `snps,dwc3` child and directly writes `dwc->glue_ops`. It also influences xHCI by adding `xhci-missing-cas-quirk` and `xhci-skip-phy-init-quirk` properties to the parent software node consumed during child setup.

## Risks
The wake IRQ handler dereferences child DWC3 state and assumes the child has probed before wake handling. The optional glue resource path leaves polarity and port-power features unavailable. Wake register programming depends on current role and xHCI presence, so stale role state can enable the wrong wake sources. Resume must restore wrapper state after power loss; missing that step can leave port power or polarity wrong.

## Test/build signals
Build requires the DWC3 core internals, OF platform support, PM runtime, clocks, and IRQ support. Runtime signals include successful child population, clock acquisition, IRQ request, role switching without autosuspend races, host/device wake from suspend, and correct restoration of glue bits after system resume.
