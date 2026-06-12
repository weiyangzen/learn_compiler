# Research: sources/linux/drivers/usb/dwc2/pci.c

## Purpose

`pci.c` is the PCI glue driver for the DWC2 HS OTG controller. It binds to PCI IDs from `params.c`, enables the PCI function, creates a generic USB PHY device, converts PCI BAR/IRQ resources into a child platform device named `dwc2`, and lets the main DWC2 platform driver perform the real controller initialization.

The file is intentionally small: it does not program DWC2 registers directly. Its job is bus adaptation and lifecycle cleanup.

## Important APIs and Data Structures

- `struct dwc2_pci_glue` stores the child DWC2 platform device and generic PHY platform device so remove can unregister them.
- `static int dwc2_pci_probe(struct pci_dev *pci, const struct pci_device_id *id)` is the PCI probe entry.
- `static void dwc2_pci_remove(struct pci_dev *pci)` unregisters the platform child and generic PHY.
- `static struct pci_driver dwc2_pci_driver` binds the name `dwc2-pci`, the `dwc2_pci_ids` table, and probe/remove callbacks.
- `module_pci_driver(dwc2_pci_driver)` provides module init/exit wiring.

## Control Flow

Probe first calls `pcim_enable_device()` and `pci_set_master()`. It registers a generic USB PHY using `usb_phy_generic_register()`, allocates a `platform_device` named `dwc2`, and builds two resources: BAR0 memory and the PCI IRQ. It attaches those resources to the platform device, sets the platform parent to the PCI device, allocates glue state with `devm_kzalloc()`, registers the child platform device, then stores glue in PCI driver data.

If any step after PHY registration fails, the error path unregisters the generic PHY and releases the platform device with `platform_device_put()`.

Remove fetches glue state, unregisters the child `dwc2` platform device, unregisters the generic PHY, and clears PCI driver data.

## Dependencies

The file uses Linux PCI, platform device, module, USB PHY generic, and USB HCD headers. It includes local `core.h` for the externally defined `dwc2_pci_ids` table. The actual PCI ID definitions and optional per-device parameter callbacks are in `params.c`.

The child platform device depends on `platform.c` registering a platform driver with the matching name `dwc2`. The generic PHY dependency provides a fallback PHY for PCI-attached cores that do not have firmware-described PHYs.

## Integration Points

This file integrates PCI hardware into the same path used by OF/ACPI platform devices. By naming the child platform device `dwc2` and supplying memory/IRQ resources, it routes the controller through `dwc2_driver_probe()` in `platform.c`. During `dwc2_init_params()`, the parent PCI device can be inspected against `dwc2_pci_ids` to apply PCI-specific parameter callbacks such as Loongson overrides.

Module metadata identifies it as the DesignWare HS OTG PCI bus glue, but the operational driver remains the platform DWC2 core.

## Risks

- The glue assumes BAR0 contains the DWC2 register window and that the PCI IRQ can be passed directly as a platform IRQ resource.
- The platform child is added after resources and parent are set; failures must preserve cleanup order to avoid leaking the generic PHY.
- Probe uses a generic PHY for all matched PCI devices. PCI integrations needing board-specific PHY behavior would need additional glue.
- The `id` argument is not directly used in probe; per-device behavior is deferred to platform probe via parent PCI matching.

## Test and Build Signals

Build validation requires `CONFIG_PCI`, USB PHY generic support, and the DWC2 platform driver objects. Runtime validation is successful creation of a `dwc2` child platform device under the PCI device, successful DWC2 core probe, IRQ delivery, and clean remove/unbind without leaked devices.

Useful tests include module load/unload, PCI hot-unbind/rebind, Loongson or HAPS matched IDs, and confirming the generic PHY unregisters when platform device creation fails.
