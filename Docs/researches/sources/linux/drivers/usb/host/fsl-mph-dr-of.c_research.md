# Research: sources/linux/drivers/usb/host/fsl-mph-dr-of.c

## Purpose
`fsl-mph-dr-of.c` is an Open Firmware platform-device expander for Freescale multi-port host (`mph`) and dual-role (`dr`) USB2 controllers. It reads device-tree properties, builds `struct fsl_usb2_platform_data`, and registers one or more child platform devices such as EHCI host, USB2 OTG, and USB device-controller drivers.

## Important APIs/Data Structures
- `struct fsl_usb2_dev_data` maps DT `dr_mode` strings to child driver names and `enum fsl_usb2_operating_modes`.
- `dr_mode_data[]` defines `"host"`, `"otg"`, and `"peripheral"` mode mappings.
- `get_dr_mode_data()` parses `dr_mode` and falls back to host mode on invalid or missing values.
- `determine_usb_phy()` maps `phy_type` strings to `enum fsl_usb2_phy_modes`.
- `fsl_usb2_device_register()` allocates a child `platform_device`, copies platform data/resources, sets DMA mask and OF node, then adds the device.
- `usb_get_ver_info()` derives Freescale USB controller version from compatible strings.
- Optional MPC512x support provides `fsl_usb2_mpc5121_init()`/`exit()` platform hooks and board-specific register setup.

## Control Flow
The probe path verifies the OF node is available and matches this driver. It seeds platform data from match data, reads `dr_mode`, then handles multi-port-host and dual-role nodes differently. MPH nodes read `port0`/`port1` enable properties and force host operating mode. DR nodes read inverted VBUS/power-fault polarity flags and use the selected operating mode. Probe then reads PHY mode, controller version, Freescale erratum flags, and `phy-clk-valid`.

If system-interface registers are required but no controller version can be determined, probe fails. Otherwise it loops over the child-driver names selected by `dr_mode_data[]`, registering each child with inherited resources and copied platform data. Remove unregisters all child platform devices through `device_for_each_child()`.

## Dependencies
This file depends on Linux platform-device, OF, clock, DMA-mask, and module APIs plus Freescale USB platform data from `<linux/fsl_devices.h>`. For MPC512x builds it uses big-endian MMIO helpers and an `"ipg"` clock. Child drivers named here, such as `fsl-ehci`, `fsl-usb2-otg`, and `fsl-usb2-udc`, are outside this file but consume the generated platform devices.

## Integration Points
- Matched against `"fsl-usb2-mph"`, `"fsl-usb2-dr"`, and, when enabled, `"fsl,mpc5121-usb2-dr"`.
- Built when `CONFIG_USB_FSL_USB2` or `CONFIG_USB_EHCI_FSL` selects `fsl-mph-dr-of.o`.
- Bridges DT-only Freescale USB controller descriptions into legacy/platform-data child drivers.
- Passes controller resources and OF node identity from the parent OF platform device to child platform devices.

## Risks
- `idx` is a static child-device ID incremented once per parent probe; duplicate or probe-order-sensitive IDs could matter to child drivers.
- The erratum property names mix hyphen and underscore spellings; DT binding mismatches can silently leave erratum flags unset.
- `fsl_usb2_device_register()` copies one `pdata` snapshot to each child; child-specific mutation after registration is not represented here.
- Probe registers children in sequence and returns on first registration failure without unregistering any children already added in that probe.

## Test/Build Signals
Build signals are `obj-$(CONFIG_USB_FSL_USB2)` and `obj-$(CONFIG_USB_EHCI_FSL)` entries for this file. Runtime validation should confirm DT match, correct child driver creation for host/otg/peripheral modes, correct PHY/controller-version fields, erratum flags reaching child drivers, and child unregistration on parent remove.
