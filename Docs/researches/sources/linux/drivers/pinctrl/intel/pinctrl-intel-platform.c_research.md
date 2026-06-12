# Research: sources/linux/drivers/pinctrl/intel/pinctrl-intel-platform.c

## Purpose

This file implements a generic firmware-described Intel PCH pinctrl/GPIO platform driver. Unlike most Intel pinctrl files that hard-code pin tables, it builds `intel_pinctrl_soc_data` dynamically from device properties and child firmware nodes, then delegates to the shared Intel pinctrl core.

## Important APIs/Data Structures

- `struct intel_platform_pins` tracks a dynamically allocated pin descriptor array and current pin count.
- `intel_platform_pinctrl_prepare_pins()` allocates pin names with `devm_kasprintf_strarray()`, normalizes hyphens to underscores, and extends the descriptor array with `devm_krealloc_array()`.
- `intel_platform_pinctrl_prepare_group()` reads `intc-gpio-group-name` and `intc-gpio-pad-count` from each child node, creates pins, and fills an `intel_padgroup`.
- `intel_platform_pinctrl_prepare_community()` reads register offsets from device properties, allocates GPP entries for child nodes, and sets `reg_num`, `base`, `size`, and `gpio_base`.
- `intel_platform_pinctrl_prepare_soc_data()` currently creates one community per device node and assigns `pins`, `npins`, `communities`, and `ncommunities`.
- `intel_platform_pinctrl_probe()` allocates the dynamic data and calls `intel_pinctrl_probe()`.

## Control Flow

ACPI HID `INTC105F` binds the platform driver. Probe allocates an empty `intel_pinctrl_soc_data`, parses top-level register offset properties, counts child nodes, parses each child as a GPIO pad group, and then calls the common Intel probe with dynamically generated pins and communities.

## Dependencies

The driver depends on the firmware property API (`device_property_read_u32`, `fwnode_property_read_*`, child-node iteration), devres allocation, string helpers, and `pinctrl-intel.h`. Actual pinctrl/GPIO/IRQ behavior is provided by `pinctrl-intel.c`.

## Integration Points

The integration point is firmware rather than a static SoC table. Required properties include `intc-gpio-pad-ownership-offset`, `intc-gpio-pad-configuration-lock-offset`, `intc-gpio-host-software-pad-ownership-offset`, `intc-gpio-gpi-interrupt-status-offset`, and `intc-gpio-gpi-interrupt-enable-offset`. Each child node must provide group name and pad count. The generated pad groups use `INTEL_GPIO_BASE_MATCH`.

## Risks

The code assumes version 1.0 of the specification with a single community per device node. Missing or malformed properties cause probe failure. Dynamic pin descriptors index by absolute pin number using `base + i`; if future firmware introduces sparse or multi-community layouts, this preparation path would need adjustment. Pin-name normalization changes hyphens to underscores, so consumers should use normalized names. There are no mux groups/functions, only GPIO/pin descriptors.

## Test/Build Signals

Build should verify property and fwnode APIs are available with ACPI. Runtime success requires binding to `INTC105F`, parsing at least one child node, registering a pinctrl device and GPIO chip, and exposing generated pin names. Negative tests should cover missing required properties, zero child nodes, and memory-allocation failures.
