# Research: sources/linux/drivers/usb/dwc2/params.c

## Purpose

`params.c` detects DWC2 hardware capabilities, establishes safe default core parameters, applies platform-specific quirks, reads firmware properties, validates parameter values against hardware, and exposes OF/ACPI/PCI match tables for the DWC2 driver.

This file is the compatibility layer between many SoC integrations and one DWC2 core driver. It decides FIFO sizes, PHY type, speed, DMA support, low-power support, OTG capability, host/gadget capabilities, and known platform workarounds.

## Important APIs and Data Structures

- `const struct of_device_id dwc2_of_match_table[]` maps compatible strings to optional parameter callback functions.
- `const struct acpi_device_id dwc2_acpi_match[]` maps ACPI IDs to parameter callbacks.
- `const struct pci_device_id dwc2_pci_ids[]` lists PCI IDs and optional `driver_data` callbacks; it is exported with `EXPORT_SYMBOL_GPL`.
- `int dwc2_get_hwparams(struct dwc2_hsotg *hsotg)` reads hardware configuration registers and fills `struct dwc2_hw_params`.
- `int dwc2_init_params(struct dwc2_hsotg *hsotg)` is the main initialization API. It sets detected defaults, reads firmware properties, applies match-data or PCI callback overrides, applies maximum-speed limiting, and validates final values.
- Platform callback functions such as `dwc2_set_bcm_params()`, `dwc2_set_rk_params()`, `dwc2_set_amlogic_params()`, `dwc2_set_stm32mp15_*_params()`, and `dwc2_set_loongson_params()` mutate `struct dwc2_core_params` for specific integrations.
- Validation helpers include `dwc2_check_param_*()`, `CHECK_RANGE`, and `CHECK_BOOL`.

## Control Flow

Probe code calls `dwc2_get_hwparams()` after a core reset. This function reads `GHWCFG1` through `GHWCFG4`, `GRXFSIZ`, and mode-specific FIFO size registers. It decodes operation mode, DMA architecture, dynamic FIFO support, host channel count, PHY support, endpoint counts, FIFO depths, LPM, descriptor-DMA, hibernation, and service-interval capability. It temporarily forces host or device mode as needed to read mode-specific reset values.

Later, `dwc2_init_params()` builds the final operational configuration. It first calls `dwc2_set_default_params()` to derive defaults from hardware parameters and the selected `dr_mode`. It then reads firmware properties such as gadget FIFO sizes, OTG capability updates, and over-current disable. Device match data or PCI `driver_data` can override defaults with platform-specific values.

After overrides, `dwc2_limit_speed()` honors `maximum-speed` where possible, then `dwc2_check_params()` validates every parameter category. Invalid values are reset or disabled based on hardware capability. Host-only checks apply host DMA, descriptor DMA, channel count, and host FIFO sizes; gadget checks apply gadget DMA and FIFO settings.

## Dependencies

The file includes Linux OF, USB OF, PCI ID, and PCI headers plus local `core.h`. It depends on register macros from `hw.h` through `core.h` and on controller state structures `dwc2_hsotg`, `dwc2_hw_params`, and `dwc2_core_params`.

It calls DWC2 helpers including `dwc2_readl()`, `dwc2_force_mode()`, `dwc2_is_fs_iot()`, `dwc2_is_hs_iot()`, and gadget FIFO helper functions. It also uses Linux firmware/property APIs such as `device_property_read_bool()`, `device_property_read_u32()`, `device_property_count_u32()`, `device_property_read_u32_array()`, `of_property_read_bool()`, `of_usb_update_otg_caps()`, and `usb_get_maximum_speed()`.

## Integration Points

`platform.c` consumes `dwc2_of_match_table` and `dwc2_acpi_match` in its platform driver. `pci.c` consumes `dwc2_pci_ids` in its PCI glue driver and creates a platform device that later reaches `dwc2_init_params()`. The HCD and gadget implementations consume `hsotg->params` for DMA mode, FIFO sizing, PHY programming, LPM, power-down mode, scheduling, and endpoint/channel limits.

The file is also a policy integration point for device tree and ACPI bindings. Compatible strings and firmware properties directly affect runtime driver behavior.

## Risks

- Parameter validation can silently coerce platform overrides back to hardware-derived defaults; this is safer than failing but can hide binding or board-description mistakes.
- Platform callback order matters: defaults and firmware properties are applied before match-data overrides, so callbacks can intentionally override firmware-derived values.
- `dwc2_set_param_phy_type()` assigns FS for FS IOT cores and then unconditionally assigns `val`; this local snapshot should be reviewed against intended behavior.
- The local source contains an apparent duplicate `CHECK_RANGE(host_channels,` line, which is a compile-risk signal in this subset.
- PCI callback lookup assumes the DWC2 platform device has a PCI parent when no firmware match data is present.

## Test and Build Signals

Build signals include successful compilation for OF, ACPI, and PCI-enabled configurations and no type mismatch in match-table callback storage. Runtime signals include correct hardware parameter decoding, no invalid-parameter warnings for known-good boards, working enumeration on platform-specific SoCs, and correct behavior when `maximum-speed`, gadget FIFO properties, or over-current properties are present.

Good coverage should test at least one generic `snps,dwc2`, one platform with callback overrides, and one PCI-attached DWC2 device. Host-only, gadget-only, and dual-role modes should each validate that only relevant host/gadget parameters are checked.
