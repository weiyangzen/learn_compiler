# Research: sources/linux/drivers/soc/versatile/soc-integrator.c

## Purpose
Registers SoC bus metadata for ARM Integrator core modules by reading the core module header ID from a syscon regmap and exposing decoded manufacturer, architecture, FPGA, build, and revision information.

## Important APIs/Data Structures
Uses global `integrator_coreid`, `integrator_cm_match`, custom sysfs attributes `manufacturer`, `arch`, `fpga`, and `build`, and `struct soc_device_attribute`. Decode helpers are `integrator_arch_str` and `integrator_fpga_str`.

## Control Flow
At `device_initcall`, the driver finds the `arm,core-module-integrator` node, obtains its syscon regmap, reads offset 0, stores the core ID globally, allocates SoC attributes, registers a SoC device with custom attribute group, and logs decoded core-module fields.

## Dependencies
Depends on OF syscon discovery, regmap, SoC bus registration, sysfs attributes, and early initcall ordering.

## Integration Points
Exposes Integrator module identity through the SoC bus and logs human-readable hardware details during boot. The Kconfig/Makefile pair controls inclusion through `CONFIG_SOC_INTEGRATOR_CM`.

## Risks
The driver uses one global ID and assumes one Integrator core module. Registration failures return generic `-ENODEV` for some cases, losing the original error. The custom attributes decode fixed bitfields and need updates for new core-module encodings.

## Test/Build Signals
Build with `CONFIG_SOC_INTEGRATOR_CM`. Runtime signals include successful syscon read, `Detected ARM core module` logs, SoC bus attributes for family `Versatile`, and custom sysfs attributes matching the raw header ID.
