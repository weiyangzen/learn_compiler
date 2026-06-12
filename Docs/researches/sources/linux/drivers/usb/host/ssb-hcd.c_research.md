# Research: sources/linux/drivers/usb/host/ssb-hcd.c

## Purpose
`ssb-hcd.c` is common USB host glue for Broadcom Sonics Silicon Backplane (SSB) USB cores. It enables SSB USB host cores, applies Broadcom-specific workarounds, and creates child `ohci-platform` and, for USB 2.0 cores, `ehci-platform` devices backed by SSB memory and IRQ resources.

## Important APIs and Data Structures
- `struct ssb_hcd_device` tracks created OHCI/EHCI platform devices and the SSB enable flags needed for resume.
- `ssb_hcd_init_chip()` enables the SSB device and selects host mode for `SSB_DEV_USB11_HOSTDEV`.
- `ssb_hcd_usb20wa()` and `ssb_hcd_5354wa()` apply USB 2.0 and BCM5354 register workarounds.
- `ssb_hcd_create_pdev()` allocates and registers `ohci-platform` or `ehci-platform` children with memory and IRQ resources plus empty platform data.
- `ssb_hcd_probe()`, `ssb_hcd_remove()`, `ssb_hcd_shutdown()`, and optional suspend/resume functions implement the SSB driver lifecycle.
- `ssb_hcd_table` matches Broadcom USB 1.1 host/device, USB 1.1 host, and USB 2.0 host cores.

## Control Flow
Probe first restricts support to embedded Broadcom chip families with top chip IDs `0x4700` or `0x5300`, sets a 32-bit DMA mask, allocates private state, enables and initializes the SSB core, reads the address match register, and creates an OHCI platform device for the base region. USB 2.0 cores also create an EHCI platform device at base plus `0x800`. If EHCI creation fails, the already-created OHCI child is unregistered. Remove unregisters child devices and disables the SSB core. Suspend disables the core; resume re-enables it using saved flags.

## Dependencies
The file depends on SSB bus APIs, platform devices, DMA mask setup, memory resources, OHCI and EHCI platform data types, and chip/core IDs from SSB headers. It relies on downstream `ohci-platform` and `ehci-platform` drivers to operate the actual USB host controllers.

## Integration Points
This driver registers as an `ssb_driver`. Its child platform devices are the integration boundary with the generic OHCI/EHCI platform HCDs. The memory layout assumption for USB 2.0 cores splits OHCI and EHCI windows at a fixed `0x800` offset. Device driver data stores the created child devices for cleanup and resume state.

## Risks
The code contains a TODO for checking whether the USB core is connected. USB 2.0 register workarounds are hard-coded offsets and values, which are chipset-sensitive. Probe is limited to specific Broadcom embedded chip families. Resume only calls `ssb_device_enable()` with saved flags and does not explicitly re-run all USB 2.0 workaround programming, which may matter if hardware lost context beyond normal SSB disable semantics.

## Test and Build Signals
Build requires SSB and platform OHCI/EHCI infrastructure. Runtime signals include successful 32-bit DMA mask setup, creation of one or two platform HCD children, and child OHCI/EHCI enumeration. Failure paths are visible as `-ENODEV`, `-EOPNOTSUPP`, child platform allocation errors, or missing USB host devices under SSB.
