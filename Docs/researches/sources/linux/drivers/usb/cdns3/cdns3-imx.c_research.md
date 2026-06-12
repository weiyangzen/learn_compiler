# Research: sources/linux/drivers/usb/cdns3/cdns3-imx.c

## Purpose
This file is the NXP i.MX glue layer for Cadence CDNS3. It powers clocks, initializes i.MX non-core USB registers, populates the generic `cdns,usb3` child, and supplies platform-specific suspend/resume handling.

## Important APIs and Data Structures
`struct cdns_imx` stores the parent device, non-core register base, bulk clock array, and child CDNS3 platform-device pointer. Register macros describe i.MX core reset, mode strap, interrupt, PHY status, OTG status, and xHCI power-management fields. `cdns_imx_pdata` passes `cdns_imx_platform_suspend()` and the `CDNS3_DEFAULT_PM_RUNTIME_ALLOW` quirk to the child via `of_dev_auxdata`.

## Control Flow
Probe maps the non-core register resource, obtains and enables the `lpm`, `bus`, `aclk`, `ipg`, and `core` clocks, waits for PHY clock validity, asserts resets, straps OTG mode with overcurrent disabled, enables host/device interrupts, releases resets, populates child devices with Cadence platform data, and enables runtime PM. Remove depopulates children, disables clocks, and disables runtime PM. Runtime PM gates clocks. System resume reacquires runtime PM and reinitializes non-core registers if reset bits indicate power loss.

## Dependencies
The file depends on platform devices, devicetree population, clock bulk APIs, MMIO access, polling helpers, runtime/system PM, and the common Cadence `core.h` platform-data contract.

## Integration Points
The child `cdns,usb3` node binds to `cdns3-plat.c`, which consumes the platform suspend callback. During host-role suspend, the callback programs xHCI PMCSR to D1, switches clock control, waits for low-power requests to drop, and enables OTG/device wakeup. Resume reverses these steps, clears RX detect P3 enable, waits for clocks and OTG readiness, and disables wakeup bits.

## Risks
The low-power sequence is host-role specific and relies on several poll timeouts; timeout warnings can indicate hardware or clock sequencing problems. Power loss during suspend requires non-core reinitialization. The compatible list is narrow (`fsl,imx8qm-usb3`), and missing any required clock prevents probe. The child platform data must remain aligned with the generic CDNS3 driver's PM expectations.

## Test and Build Signals
Build coverage comes from `USB_CDNS3_IMX` with `ARCH_MXC` or `COMPILE_TEST`. Runtime signals include successful child creation, clock-valid polling, OTG-mode strap, generic CDNS3 probe beneath the i.MX wrapper, host suspend/resume without OTG readiness timeouts, and resume from power loss reinitializing the non-core block.
