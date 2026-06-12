# Research: sources/linux/drivers/usb/host/ohci-platform.c

## Purpose
`ohci-platform.c` is the generic platform/Device Tree OHCI glue driver. It handles clocks, resets, endian/port properties, runtime/system PM setup, resource mapping, and registration of the shared OHCI core for non-PCI platform devices.

## Important APIs/data structures
- `struct ohci_platform_priv` stores up to four clocks and an optional reset-control array.
- Default `struct usb_ohci_pdata` provides `power_on`, `power_suspend`, and `power_off` callbacks.
- DT properties include `big-endian-regs`, `big-endian-desc`, `big-endian`, `no-big-frame-no`, `remote-wakeup-connected`, and `num-ports`.
- OF matches include `"generic-ohci"`, `"cavium,octeon-6335-ohci"`, and `"ti,ohci-omap3"`.

## Control flow
Probe chooses platform data or defaults, coerces a 32-bit DMA mask, gets IRQ, creates the HCD, parses DT clocks/resets/properties when using defaults, validates endian Kconfig support, enables PM runtime, powers the controller, maps MMIO, records resources/TPL support, and calls `usb_add_hcd()`. Remove resumes the device, removes the HCD, powers off, asserts reset, releases clocks, disables PM runtime, and drops the HCD. System suspend calls `ohci_suspend()`, powers down, and asserts reset; resume deasserts reset, powers on, calls `ohci_resume()`, and refreshes PM runtime state.

## Dependencies
Depends on platform bus, OF, common clock framework, reset controller framework, PM runtime/system sleep, USB OF helper for TPL support, DMA mask setup, and shared OHCI core.

## Integration points
Uses `ohci_init_driver()` with extra private data. DT and platform-data flags feed directly into `ohci->flags`, `ohci->hc_control`, and `ohci->num_ports`, which affect endian accessors, frame-number handling, wakeup, and hub reporting.

## Risks
Incorrect DT endian properties without matching Kconfig options cause probe failure. Clock acquisition stops at the first non-defer error, so clock ordering matters. Reset assertion/deassertion must stay balanced across probe error, remove, suspend, and resume. `dev->dev.platform_data` is temporarily assigned defaults and must be cleared on cleanup to avoid stale pointers.

## Test/build signals
Build with OF, clock, reset, PM sleep, and both endian configs where needed. Runtime signals include successful async platform probe, correct clock/reset sequencing, DT property effects on endian and port count, suspend/resume with reset cycling, and no resource leaks on probe deferral or failed `usb_add_hcd()`.
