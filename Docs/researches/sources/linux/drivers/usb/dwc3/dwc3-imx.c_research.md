# Research: sources/linux/drivers/usb/dwc3/dwc3-imx.c

## Purpose
`dwc3-imx.c` is the NXP i.MX8MP DWC3 glue driver. It configures i.MX USB wrapper registers, manages wakeup IRQs and wakeup-source programming, supplies xHCI software quirks, embeds and probes the common DWC3 core, and sequences wrapper clocks around runtime and system PM.

## Important APIs/Data Structures
`struct dwc3_imx` embeds `struct dwc3` and stores wrapper MMIO bases (`blkctl_base`, optional `glue_base`), `hsio` and `suspend` clocks, wakeup IRQ, PM/wakeup flags, and firmware property flags for permanent attachment, port power control, overcurrent polarity, and power polarity. `dwc3_imx_glue_ops` implements `pre_set_role` to change DWC3 autosuspend policy before host/device role changes. A software node adds xHCI quirks `xhci-missing-cas-quirk` and `xhci-skip-phy-init-quirk`.

## Control Flow
Probe reads i.MX properties, maps `blkctl`, optionally maps `glue`, fetches the named `core` memory resource, enables `hsio` and `suspend` clocks, requests the `"wakeup"` IRQ with `IRQF_NO_AUTOEN`, attaches the software node, configures glue registers, embeds `struct dwc3` with i.MX glue ops, sets `needs_full_reinit`, and calls `dwc3_core_probe()`. Remove calls `dwc3_core_remove()` and removes the software node.

`dwc3_imx_configure_glue()` programs permanent USB2/USB3 attach bits, port power control, and polarity bits. Runtime/system suspend call common DWC3 suspend first, then enable wrapper wakeup and IRQ tracking. The interrupt handler only acts while PM-suspended, disables the wake IRQ, marks wakeup pending, and resumes either xHCI host or the DWC3 device. Resume disables wakeup, restores glue configuration after possible power loss, balances runtime PM for gadget wakeups, and delays briefly for host clock switching after wake.

System suspend additionally enables IRQ wake and out-of-band wake when wakeup-capable, or disables the suspend clock otherwise, then disables the hsio clock. System resume reverses clocks/IRQ wake, runs wrapper resume, and calls common DWC3 resume. Runtime PM forwards idle handling to common DWC3.

## Dependencies
The driver depends on platform resources, OF matching, clocks, threaded IRQs, runtime PM, and local `core.h`/`glue.h`. It directly uses common DWC3 core and PM exports and `struct dwc3_glue_ops`.

## Integration Points
This is a flattened driver embedding `struct dwc3`, so it passes the core memory resource directly into `dwc3_core_probe()`. Glue callbacks integrate with `drd.c` role switching to disable DWC3 autosuspend while entering host mode. The software node affects the xHCI child created by common DWC3 host init. `needs_full_reinit` tells the common PM path the core may lose power during system suspend.

## Risks
Wakeup handling spans wrapper IRQ state, DWC3 runtime PM, xHCI runtime PM, and system wake configuration. Missing IRQ disable/enable balancing can leave wake storms or lost wake events. Glue register state is restored after resume because power loss is expected; new wrapper settings must be included there. Host mode intentionally disables autosuspend during role switch to avoid missing connect events while xHCI RUN/STOP is cleared. Error paths after software-node creation must remove the node, as probe does on `dwc3_core_probe()` failure.

## Test/Build Signals
Build with `"nxp,imx8mp-dwc3"` OF support, clocks, PM, IRQ, DWC3 host/gadget/DRD, and xHCI. Runtime signals include correct glue register programming, child DWC3 core probe, xHCI quirks present through software node, wakeup IRQ disabled when active and enabled during suspend, successful host/device wake from runtime/system suspend, and clean clock sequencing during system sleep.
