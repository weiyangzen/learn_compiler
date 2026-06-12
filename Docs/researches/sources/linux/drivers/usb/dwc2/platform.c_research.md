# Research: sources/linux/drivers/usb/dwc2/platform.c

## Purpose

`platform.c` is the main platform driver for the DWC2 HS OTG controller. It manages low-level resources, validates the hardware core, chooses host/device/OTG mode, initializes parameters, starts gadget and/or host subdrivers, wires debugfs and dual-role support, and implements system suspend/resume and shutdown handling.

This file is the central probe/remove lifecycle for DWC2 regardless of whether the platform device came from device tree, ACPI, or the PCI glue driver.

## Important APIs and Data Structures

- `static int dwc2_driver_probe(struct platform_device *dev)` is the main initialization path.
- `static void dwc2_driver_remove(struct platform_device *dev)` tears down hibernation/partial-power/clock-gating state, debugfs, HCD, gadget, DRD, regulators, and low-level hardware.
- `static void dwc2_driver_shutdown(struct platform_device *dev)` disables global interrupts, synchronizes the IRQ, and powers down low-level resources.
- `int dwc2_lowlevel_hw_enable(struct dwc2_hsotg *hsotg)` and `int dwc2_lowlevel_hw_disable(struct dwc2_hsotg *hsotg)` wrap regulators, clocks, and PHY operations and maintain `ll_hw_enabled`.
- `int dwc2_check_core_version(struct dwc2_hsotg *hsotg)` validates `GSNPSID` against supported DWC2 IDs.
- `static const struct dev_pm_ops dwc2_dev_pm_ops` provides system sleep callbacks.
- `static struct platform_driver dwc2_platform_driver` binds the `dwc2` name, OF/ACPI match tables, PM ops, probe, remove, and shutdown.

The main data structure is `struct dwc2_hsotg`, allocated in probe and stored as platform driver data.

## Control Flow

Probe allocates `dwc2_hsotg`, sets a 32-bit coherent DMA mask, maps the first memory resource, initializes low-level resource handles, initializes the spinlock, gets optional VBUS regulator, and enables regulators, clocks, and PHYs. It then checks core endianness, resolves `dr_mode` against hardware and Kconfig capability, reads wake-related properties, validates the core ID, performs a core reset, reads hardware parameters, gets the IRQ, and registers the common interrupt handler.

After core setup, probe forces the selected role mode, initializes parameters, optionally enables STM32 ID/VBUS detection, initializes dual-role support, starts gadget support when not host-only, marks wakeup capability if required, initializes host support when not peripheral-only, stores driver data, initializes debugfs, optionally powers down low-level hardware for peripheral-only mode, and finally registers the USB gadget UDC when gadget support is enabled.

Remove and shutdown reverse runtime state carefully. Remove exits hibernation, partial power-down, or clock gating before tearing down debugfs, HCD, gadget, DRD, STM regulators, and low-level hardware. Shutdown prioritizes disabling interrupts and synchronizing with the IRQ before disabling resources.

Suspend backs up critical host or gadget registers, suspends gadget/DRD state, handles STM32 ID/VBUS detection overrides, and may power off PHY resources. Resume re-enables PHY resources, restores critical registers if power-domain loss is detected, restores STM32 detection, reapplies forced role mode or resumes DRD, and resumes gadget mode if active.

## Dependencies

The file uses Linux platform, clock, regulator, reset, generic PHY, USB PHY, OF USB, DMA mapping, PM, IRQ, and module APIs. It includes local `core.h`, `hcd.h`, and `debug.h`.

It depends on match tables and parameter initialization from `params.c`, host lifecycle from HCD code, gadget lifecycle from gadget code, dual-role support from DRD code, core reset/mode helpers, low-power/hibernation helpers, and register macros from `hw.h`.

## Integration Points

OF and ACPI matching are wired through `dwc2_of_match_table` and `dwc2_acpi_match`. PCI integration reaches this driver through `pci.c`, which creates a child platform device named `dwc2`. The interrupt integration point is `dwc2_handle_common_intr`, requested with `IRQF_SHARED`.

Host and gadget integration are role-dependent. `dwc2_hcd_init()` and `dwc2_hcd_remove()` manage host mode; `dwc2_gadget_init()`, `usb_add_gadget_udc()`, and `dwc2_hsotg_remove()` manage peripheral mode. DRD integration is initialized before role-specific subsystems so role switching can coordinate them.

## Risks

- Resource ordering is delicate. Clocks, regulators, PHY init/power, resets, and optional STM32 regulators must be unwound in the right order on both errors and removal.
- Role selection combines hardware capability, Kconfig, and firmware `dr_mode`; invalid combinations fail probe.
- Peripheral-only mode disables low-level hardware after probe because gadget code manages it independently, which makes suspend/resume early returns depend on `ll_hw_enabled`.
- Power-domain loss detection relies on `GUSBCFG_TOUTCAL_MASK`; incorrect assumptions could skip needed restore or restore unnecessarily.
- The local source contains a duplicated assignment of `retval = hsotg->irq;` in the IRQ error path, which is harmless but indicates snapshot churn.

## Test and Build Signals

Build validation should cover host-only, peripheral-only, and dual-role DWC2 configurations, plus OF, ACPI, and PCI-created platform devices. Runtime validation should include successful probe/remove, IRQ registration, host enumeration, gadget UDC registration, dual-role switching, shutdown, and system suspend/resume.

Important log signals are bad `GSNPSID`, failed resource acquisition through `dev_err_probe`, role mismatch warnings, parameter validation warnings, and low-power exit failures during remove.
