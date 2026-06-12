# Research: sources/linux/drivers/pinctrl/intel/pinctrl-meteorpoint.c

## Purpose

This file describes Intel Meteor Point PCH pinctrl/GPIO hardware. It is a static descriptor driver that maps Meteor Point-S pins, GPPs, and communities into the shared Intel pinctrl core.

## Important APIs/Data Structures

- `MTP_*` register macros set PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE offsets.
- `MTP_COMMUNITY()` wraps `INTEL_COMMUNITY_GPPS()`.
- `mtps_pins` defines 339 pins, covering GPP_D/R/J/A/B/C/H/S/E/K/F/I, DIR_ESPI, SPI0, JTAG_CPU, and several vGPIO ranges.
- `mtps_community0_gpps` through `mtps_community5_gpps` assign pin ranges to GPP register numbers and GPIO bases.
- `mtps_communities` maps five MMIO communities to the GPP tables.
- `mtps_soc_data` provides pins and communities only, with no explicit mux groups/functions.

## Control Flow

ACPI HID `INTC1084` selects `mtps_soc_data`. The platform driver's `.probe` is `intel_pinctrl_probe_by_hid`, and `module_platform_driver()` handles driver registration. All runtime behavior is delegated to `pinctrl-intel.c`.

## Dependencies

The driver depends on the shared Intel pinctrl core through `pinctrl-intel.h`, platform-device support, ACPI matching, module support, and PM helpers. It imports namespace `PINCTRL_INTEL`.

## Integration Points

Meteor Point integrates with gpiolib through explicit GPP GPIO bases that increase in 32-line blocks. ACPI supplies the match data, platform resources supply community BARs and IRQ, and the generic Intel core supplies pinctrl registration, GPIO IRQ handling, pinconf, and PM.

## Risks

The descriptor has many ranges and virtual GPIO groups, making off-by-one mistakes likely during maintenance. GPIO bases differ from pin bases, so incorrect bases would misroute GPIO offsets and IRQ hwirqs. No named mux groups/functions are defined, limiting pinmux exposure. Community numbering in variable names includes hardware-style skips, while the core iterates array entries and uses explicit `barno`.

## Test/Build Signals

Build should confirm `INTC1084` match-table generation and `PINCTRL_INTEL` import. Runtime checks should bind the driver, expose 339 pins, register five communities, verify GPIO ranges for representative GPP and vGPIO groups, and test interrupt status/enable handling through MTP offsets.
