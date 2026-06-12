# Research: sources/linux/drivers/usb/cdns3/cdns3-ti.c

## Purpose
This file is the Texas Instruments glue layer for Cadence CDNS3 on TI SoCs. It configures wrapper registers, validates reference-clock rates, applies TI-specific quirks, populates the generic Cadence child, and maintains wrapper state across runtime PM.

## Important APIs and Data Structures
`struct cdns_ti` stores the device, wrapper register base, `usb2_only` and `vbus_divider` properties, `ref` and `lpm` clocks, and the encoded reference-clock rate. `enum modestrap_mode` describes host, peripheral, and none straps. `cdns_ti_pdata` passes the `CDNS3_DRD_SUSPEND_RESIDENCY_ENABLE` quirk to the `cdns,usb3` child for TI erratum handling.

## Control Flow
Probe maps wrapper registers, obtains `ref` and `lpm` clocks, converts the USB2 reference clock rate to a table index, reads optional `ti,vbus-divider` and `ti,usb2-only` properties, resets and initializes wrapper hardware, enables runtime PM, resumes the wrapper, and populates child devices with Cadence platform data. Runtime resume checks whether reset and modestrap bits are still initialized and reruns wrapper setup if needed. Remove unregisters children and disables runtime PM.

## Dependencies
The file depends on platform devices, MMIO, clock APIs, devicetree child population with auxdata, runtime/system PM, firmware properties, and Cadence `core.h` platform-data definitions.

## Integration Points
The child `cdns,usb3` platform device binds to the generic CDNS3 platform driver and receives TI quirks through auxdata. Wrapper programming sets PLL reference selection, VBUS divider behavior, optional USB2-only mode, and default modestrap before the child controller uses the hardware.

## Risks
Only reference-clock rates present in `cdns_ti_rate_table` are accepted. If runtime PM loses wrapper state, child behavior depends on `cdns_ti_runtime_resume()` restoring reset and modestrap bits. The `usb2_only` and VBUS divider properties directly affect physical connectivity. Child creation must happen after reset deassertion and static config programming.

## Test and Build Signals
Build coverage requires `USB_CDNS3_TI` with `ARCH_K3` or `COMPILE_TEST`. Runtime signals include successful probing on `ti,j721e-usb` and `ti,am64-usb`, accepted reference clock rate, child CDNS3 device creation, quirk propagation, stable runtime resume after wrapper reset, and correct behavior in USB2-only and VBUS-divider configurations.
