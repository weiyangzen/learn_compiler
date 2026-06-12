# Research: sources/linux/drivers/usb/host/xhci-plat.c

## Purpose

`xhci-plat.c` is the generic platform-bus glue for xHCI controllers. It handles platform resources, clocks, resets, PHYs, firmware/OF/ACPI match data, root-hub creation, PM callbacks, and a callback-based private quirk model.

## Important APIs/Data Structures

- `xhci_plat_hc_driver` is initialized with platform overrides.
- `struct xhci_plat_priv` from `xhci-plat.h` carries quirk bits and optional callbacks.
- `xhci_plat_probe()` is exported so SoC-specific wrappers can reuse generic platform setup with custom `xhci_plat_priv`.
- `xhci_plat_remove()` and `xhci_plat_pm_ops` are exported for wrappers.
- `xhci_priv_*_quirk()` helpers dispatch optional init/start/suspend/resume/post-resume callbacks.
- Built-in match data covers generic xHCI, Marvell Armada, and Broadcom platform variants.

## Control Flow

Generic probe chooses a firmware-visible `sysdev`, coerces DMA mask if needed, enables runtime PM, creates the primary HCD, maps the first MMIO resource, gets optional `reg` and unnamed clocks plus reset array, deasserts resets, enables clocks, copies matched private data, parses device properties for xHCI quirks and interrupt moderation, optionally initializes USB PHYs, registers the primary HCD, creates/registers a shared USB3 HCD when needed, enables streams when possible, then forbids runtime PM by default. Setup invokes private init quirks before `xhci_gen_setup()`. Start invokes private start callback before `xhci_run()`. Remove and PM unwind HCDs, PHYs, clocks, resets, and xHCI core state.

## Dependencies

This file depends on platform device, OF/ACPI matching, DMA mask handling, clocks, resets, USB PHYs, USB HCD platform helpers, xHCI sideband checks, and the generic xHCI core. It includes `xhci-mvebu.h` to install Marvell MBus init callbacks.

## Integration Points

It registers the generic `xhci-hcd` platform driver and exports probe/remove/PM for Renesas platform glue. Device-tree or platform data provides `struct xhci_plat_priv` to add quirks like `XHCI_RESET_ON_RESUME`, `XHCI_SUSPEND_RESUME_CLKS`, `XHCI_SKIP_PHY_INIT`, and SoC-specific callback hooks.

## Risks

The driver supports many embedding styles: direct firmware node, child of another platform device, and PCI-grandchild DWC3 style. Choosing the wrong `sysdev` affects DMA masks and firmware properties. Resource unwind must handle primary/shared HCD asymmetry. Sideband users can suppress suspend/resume, which must remain coordinated with normal PM. Clock-suspend behavior depends on both wakeup policy and quirk bits.

## Test/Build Signals

Build with platform xHCI, OF, ACPI, and SoC wrappers validates exported interfaces. Runtime signals include successful MMIO mapping, reset deassertion, clock/PHY enablement, both root hubs registering when applicable, property-derived quirks taking effect, and suspend/resume/runtime PM without lost clocks or stuck resets.
