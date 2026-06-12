# Research: sources/linux/drivers/pinctrl/intel/pinctrl-jasperlake.c

## Purpose

This file describes Intel Jasper Lake PCH pinctrl/GPIO hardware for the shared Intel pinctrl core. It is a static descriptor driver: pin names, pad groups, communities, and ACPI binding are defined locally, while behavior comes from `pinctrl-intel.c`.

## Important APIs/Data Structures

- `JSL_*` macros define PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE offsets.
- `JSL_COMMUNITY()` wraps `INTEL_COMMUNITY_GPPS()` for explicit variable-size GPPs.
- `jsl_pins` defines 233 pins across groups such as GPP_F, SPI, GPP_B/A/S/R/H/D/C/E/G, vGPIO, and HVCMOS.
- `jsl_community0_gpps`, `jsl_community1_gpps`, `jsl_community4_gpps`, and `jsl_community5_gpps` define GPIO base mapping. SPI and HVCMOS groups use `INTEL_GPIO_BASE_NOMAP`; GPP_G uses `INTEL_GPIO_BASE_ZERO`.
- `jsl_communities` maps those GPP tables onto four MMIO BAR-backed communities.
- `jsl_soc_data` provides pins and communities without explicit mux groups/functions.

## Control Flow

ACPI HID `INT34C8` maps directly to `jsl_soc_data`. The platform driver uses `intel_pinctrl_probe_by_hid`, so the generic Intel core performs all runtime setup. Standard `module_platform_driver()` handles module registration.

## Dependencies

This file depends on `pinctrl-intel.h`, platform-driver infrastructure, ACPI device matching, and PM helpers. It imports the `PINCTRL_INTEL` namespace.

## Integration Points

The core uses Jasper Lake GPP data to create GPIO ranges and interrupt mappings. The special GPIO-base sentinels are important integration points: NOMAP groups are not exposed as GPIO ranges, and the zero-based GPP_G range is exposed starting at GPIO offset 0 despite its high pin numbers.

## Risks

Jasper Lake's GPIO bases are not a simple copy of pin bases, so incorrect GPP entries can produce wrong gpiolib offsets and IRQ routing. NOMAP groups must remain hidden if firmware or hardware reserves them. Because this file has no mux group/function arrays, consumers must not expect named pinmux functions from this descriptor. The community variable names skip numbers to mirror hardware community numbering, which can be confusing during edits.

## Test/Build Signals

Build should confirm `INT34C8` match data and `PINCTRL_INTEL` imports. Runtime validation should bind the driver, expose 233 pins, create GPIO ranges that omit SPI/HVCMOS, verify GPP_G starts at GPIO base 0, and exercise GPIO interrupt masking/clearing through the JSL register offsets.
