# Research: sources/linux/drivers/acpi/arm64/amba.c

## Purpose
This file adds ACPI enumeration support for a small set of AMBA devices on arm64. It attaches an ACPI scan handler, converts ACPI resources into an `amba_device`, and registers a dummy APB clock expected by some AMBA drivers.

## Important APIs/data structures
- `amba_id_list[]` is the supported ACPI HID table.
- `amba_handler_attach()` is the main attach callback translating ACPI-described resources into AMBA resources.
- `amba_register_dummy_clk()` provides a fixed-rate `apb_pclk` clock alias.

## Control flow
- `acpi_amba_init()` registers the dummy clock and adds the ACPI scan handler.
- When a matching ACPI node is discovered, `amba_handler_attach()` skips nodes that already have a physical device, allocates an `amba_device`, collects memory and IRQ resources, assigns parent/fwnode information, and calls `amba_device_add()`.
- On failure, it frees resources through `amba_device_put()`.

## Dependencies
- Depends on ACPI namespace scanning, the AMBA bus layer, clock registration helpers, and generic resource parsing.

## Integration points
- Called from `acpi_arch_init()` when `CONFIG_ARM_AMBA` is enabled.
- Connects ACPI-discovered peripherals to existing AMBA drivers without requiring DT-based enumeration.

## Risks
- Only the first memory resource is honored, so unusual ACPI descriptions with multiple MMIO windows are not fully represented.
- The dummy clock is a compatibility convenience; drivers depending on more accurate clock topology will not get it from here.
- Unsupported resource types only emit warnings and are ignored.

## Test/build signals
- Runtime success is implicit when matching AMBA devices appear and bind to their normal AMBA drivers.
- Errors surface as allocation/resource warnings or `amba_device_add()` failures.
