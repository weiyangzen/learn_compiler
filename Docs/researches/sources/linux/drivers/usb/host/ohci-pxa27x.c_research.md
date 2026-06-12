# Research: sources/linux/drivers/usb/host/ohci-pxa27x.c

## Purpose
`ohci-pxa27x.c` is bus glue for PXA27x/PXA3x OHCI-like USB host controllers. It handles PXA-specific UHC registers, port power modes, VBUS regulators, optional DT-to-platform-data conversion, and PM around the shared OHCI core.

## Important APIs/data structures
- `struct pxa27x_ohci` stores the host clock, MMIO base, three VBUS regulators, and regulator state.
- Numerous `UHC*` register and bit macros describe the PXA host-controller extension registers.
- `pxa27x_ohci_hub_control()` wraps generic hub control to manage VBUS regulators on port power requests.
- `pxa27x_start_hc()`/`pxa27x_stop_hc()` perform clock, reset, platform callback, and sleep-standby setup.
- DT compatible is `"marvell,pxa-ohci"`.

## Control flow
Probe optionally builds platform data from DT, obtains IRQ and clock, creates/maps the HCD, stores private PXA state, obtains per-port regulators for enabled ports, starts hardware, selects power-management mode, forces `ohci->num_ports = 3`, and calls `usb_add_hcd()`. Hub control intercepts `SetPortFeature`/`ClearPortFeature` for `USB_PORT_FEAT_POWER` to toggle regulators before delegating to `ohci_hub_control()`. Remove removes the HCD, stops hardware, disables all VBUS regulators, and releases the HCD. PM suspend/resume uses shared OHCI PM helpers plus PXA start/stop.

## Dependencies
Depends on PXA platform data, PXA OTG pin hold helper, common clock framework, regulator framework, OF parsing, DMA mask coercion for DT, platform resources, and shared OHCI core.

## Integration points
Uses `ohci_init_driver()` with extra private data, then manually overrides `.hub_control`. Platform-data callbacks `init()` and `exit()` allow board-specific setup. Hub power requests from usbcore become regulator operations before OHCI root-hub register changes.

## Risks
Regulator acquisition results are stored even when error pointers are returned; later helper tolerates `IS_ERR_OR_NULL()`, but probe does not fail on missing enabled-port VBUS supplies. Busy-waiting on `UHCHR_FSBIR` has no timeout. The hardware has incorrect NDP, so `num_ports` is forced to 3; mismatches with board wiring can confuse hub state. DT path creates platform data in `dev.platform_data`, so lifecycle expectations must remain clear.

## Test/build signals
Build with PXA, OF, regulator, clock, and PM options. Runtime signals include correct port enable flags, VBUS regulator toggling on hub power commands, enumeration on all configured ports, suspend/resume after controller stop/start, and no hangs in the FSBIR reset wait.
