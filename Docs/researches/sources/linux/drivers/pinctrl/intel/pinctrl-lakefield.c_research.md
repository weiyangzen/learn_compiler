# Research: sources/linux/drivers/pinctrl/intel/pinctrl-lakefield.c

## Purpose

This file is the Intel Lakefield PCH pinctrl/GPIO descriptor. It maps Lakefield's East, Northwest, West, and Southeast pin communities into static data for the shared Intel pinctrl core.

## Important APIs/Data Structures

- `LKF_*` register offset macros describe PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE.
- `LKF_COMMUNITY()` wraps `INTEL_COMMUNITY_GPPS()`.
- `lkf_pins` defines 267 pins, grouped by source comments into physical regions such as EAST, NORTHWEST, WEST, and SOUTHEAST.
- `lkf_community0_gpps` through `lkf_community3_gpps` define GPP ranges and GPIO bases.
- `lkf_communities` maps the four physical communities to BAR numbers 0 through 3.
- `lkf_soc_data` contains only pins and communities; mux groups/functions are not defined in this file.

## Control Flow

ACPI HID `INT34C4` selects `lkf_soc_data`. Probe is `intel_pinctrl_probe_by_hid`, which delegates immediately to the common Intel pinctrl probe. Registration is handled by `module_platform_driver()`.

## Dependencies

The file depends on `pinctrl-intel.h` and the shared core for all pinctrl/GPIO/IRQ/pinconf/PM implementation. It also depends on platform MMIO resources matching the four BAR numbers in `lkf_communities`.

## Integration Points

Lakefield integrates with pinctrl and gpiolib through `intel_pinctrl_soc_data`. GPIO ranges are explicit and may have GPIO bases rounded to 32-wide blocks rather than equal to pin bases. The PM pointer uses `intel_pinctrl_pm_ops`, so sleep/resume behavior is shared with other Intel GPIO controllers.

## Risks

The file is highly sensitive to pin ordering and community boundaries. A wrong GPP size or GPIO base can shift all later GPIO offsets. Because there are no explicit pinmux groups, peripheral muxing is not surfaced as named functions here. Multiple communities imply multiple MMIO resources; missing firmware resources will fail generic probe.

## Test/Build Signals

Build should validate ACPI table generation and shared namespace imports. Runtime tests should confirm `INT34C4` binds, four communities map, 267 pins appear in pinctrl, GPIO ranges align with the EAST/NORTHWEST/WEST/SOUTHEAST GPP tables, and interrupts work from each GPI_IS/GPI_IE block.
