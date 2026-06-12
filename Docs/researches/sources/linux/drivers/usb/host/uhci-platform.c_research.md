# Research: sources/linux/drivers/usb/host/uhci-platform.c

## Purpose
`uhci-platform.c` is generic platform-device glue for non-PCI UHCI controllers. It maps memory resources, handles DMA mask setup, optional device-tree properties, optional clock and reset controls, Aspeed-specific workarounds, and registers a platform `hc_driver` backed by the common UHCI core.

## Important APIs and Data Structures
- `uhci_platform_init()` installs generic reset callbacks, counts ports when device tree did not provide them, and resets the controller if needed.
- `uhci_platform_hc_driver` provides common UHCI HCD callbacks for MMIO platform controllers.
- `uhci_hcd_platform_probe()` performs platform resource, DMA, clock, reset, IRQ, HCD creation, and device-tree initialization.
- `uhci_hcd_platform_remove()` tears down reset/clock state, removes the HCD, and releases it.
- `uhci_hcd_platform_shutdown()` quiesces the controller through `uhci_hc_died()`.
- `platform_uhci_ids` matches `generic-uhci`, `platform-uhci`, and Aspeed AST2700 data-bearing compatible strings; probe also checks AST2400/2500/2600/2700 strings for `is_aspeed`.

## Control Flow
Probe rejects disabled USB, chooses a 64-bit DMA mask if match data is present, coerces coherent DMA mask, creates an HCD, maps resource 0, stores `uhci->regs`, reads `#ports` if present, enables Aspeed workarounds if compatible, enables an optional clock, deasserts optional shared resets, obtains IRQ 0, and calls `usb_add_hcd()` with `IRQF_SHARED`. Failure unwinds reset, clock, and HCD allocation in reverse order. Remove asserts resets, disables the clock, removes the HCD, and drops the reference.

## Dependencies
The file depends on platform-device, OF, clock, reset-control, DMA mask, and usbcore HCD APIs, plus UHCI non-PCI register support in `uhci-hcd.h`. It is included into `uhci-hcd.c` when `CONFIG_USB_UHCI_PLATFORM` is enabled.

## Integration Points
The platform driver is registered by the common UHCI module through the `PLATFORM_DRIVER` macro. Device-tree properties influence `rh_numports` and Aspeed behavior. The common UHCI core supplies URB, hub, IRQ, frame, endpoint, PM, reset, start, and stop behavior through the platform `hc_driver`. `MODULE_SOFTDEP("pre: ehci_platform")` influences load order.

## Risks
The OF match table explicitly includes Aspeed AST2700 data for 64-bit DMA but Aspeed workaround detection checks several compatible strings separately; device-tree binding consistency matters. Remove asserts reset and disables clock before `usb_remove_hcd()`, which may be riskier than removing the HCD first if hardware access occurs during removal callbacks. Optional clock/reset APIs must tolerate absent resources.

## Test and Build Signals
Build requires non-PCI UHCI platform support plus clock/reset APIs. Runtime success signals include resource mapping, DMA mask setup, optional `#ports` log, Aspeed workaround log on matching SoCs, clock/reset enablement, IRQ acquisition, and root-hub enumeration.
