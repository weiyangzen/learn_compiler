# Research: sources/linux/drivers/usb/host/bcma-hcd.c

## Purpose
This file is Broadcom BCMA bus glue for USB host cores. It initializes BCMA USB20/USB30 cores, handles Broadcom-specific reset and PHY setup sequences, and creates child platform devices for generic OHCI/EHCI platform host drivers when needed.

## Important APIs and Data Structures
- `struct bcma_hcd_device` stores the BCMA core, optional child EHCI/OHCI platform devices, and an optional VCC GPIO.
- `bcma_hcd_probe()`, `bcma_hcd_remove()`, `bcma_hcd_shutdown()`, suspend, and resume implement the `struct bcma_driver` lifecycle.
- `bcma_hcd_create_pdev()` allocates platform devices with memory and IRQ resources for `ohci-platform` or `ehci-platform`.
- Initialization helpers cover old MIPS USB2 cores, old ARM USB2 cores, Northstar USB2, and Northstar USB3.
- Empty `usb_ehci_pdata` and `usb_ohci_pdata` structures are passed into generic platform HCD children.

## Control Flow
- Probe allocates `bcma_hcd_device`, obtains an optional `vcc` GPIO asserted high, then switches on `core->id.id`.
- Old USB20 cores use an ARM path with PMU/PLL setup and OF child population, or a MIPS path that enables the core, applies PHY/workaround sequences, and creates OHCI/EHCI platform devices.
- Northstar USB20 enables the core, applies host-controller tuning for certain chip IDs, and populates device-tree children.
- USB30 currently enables the core and populates OF children.
- Remove unregisters child platform devices if they were created, then disables the BCMA core.
- Shutdown and PM paths drive the VCC GPIO low/high and disable or enable the core.

## Dependencies
- Depends on the BCMA bus API, Broadcom chip IDs, PMU registers, and optional MIPS CPU clock helpers.
- Uses GPIO descriptor, platform-device, OF population, and USB EHCI/OHCI platform-data headers.
- Child HCD operation depends on `ehci-platform` and `ohci-platform` drivers being available through Kconfig and Makefile selections.

## Integration Points
- Registered with `module_bcma_driver(bcma_hcd_driver)` and matched by BCMA core IDs for USB20 host, Northstar USB20, and Northstar USB30.
- On MIPS old USB20 hardware, this driver creates the actual Linux HCD devices consumed by generic platform host drivers.
- On OF-capable ARM/Northstar paths, it acts as a parent initializer and then delegates child creation to `of_platform_default_populate()`.
- Power GPIO and BCMA core enable state affect all downstream host controllers on the core.

## Risks
- Many register constants are magic Broadcom offsets; wrong chip/revision detection can leave PHYs or PLLs misconfigured.
- The old USB2 core can contain both OHCI and EHCI functions but must only be reset once, so child-driver ordering is sensitive.
- DMA mask setup must succeed before child devices can safely use DMA.
- Suspend/resume only toggles core/GPIO and does not recreate child state; correctness depends on child HCD PM behavior and hardware retention.
- Some initialization branches are architecture-gated with `IS_ENABLED(CONFIG_ARM)` and `IS_ENABLED(CONFIG_MIPS)`, so unsupported builds return `-ENOTSUPP`.

## Test and Build Signals
- Compile coverage comes from `CONFIG_USB_HCD_BCMA`.
- Build signals include successful inclusion of BCMA, GPIO, OF, EHCI platform-data, and OHCI platform-data headers.
- Runtime success is visible as child `ehci-platform`/`ohci-platform` devices or OF-populated children appearing under a BCMA USB core.
- Failure signals include PMU-core lookup errors, PLL wait timeouts, platform-device allocation failures, and missing VCC GPIO deferral or errors.
