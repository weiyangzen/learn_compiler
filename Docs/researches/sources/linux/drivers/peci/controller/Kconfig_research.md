# Research: sources/linux/drivers/peci/controller/Kconfig

## Purpose
Defines hardware-specific PECI controller driver configuration for ASPEED and Nuvoton NPCM SoCs.

## Important APIs/data structures
Provides `config PECI_ASPEED` and `config PECI_NPCM`, both tristate. ASPEED depends on `ARCH_ASPEED || COMPILE_TEST`, OF, MMIO, and common clock support. NPCM depends on `ARCH_NPCM || COMPILE_TEST`, OF, and selects `REGMAP_MMIO`.

## Control flow
These options are sourced only inside the top-level PECI menu. Selecting either symbol enables the matching controller object in the controller Makefile.

## Dependencies
Depends on platform architecture symbols, Open Firmware device tree support, MMIO/register access infrastructure, and clock/regmap frameworks as required by each controller.

## Integration points
`PECI_ASPEED` builds the ASPEED AST2400/2500/2600 BMC controller. `PECI_NPCM` builds Nuvoton NPCM7XX/NPCM8XX controller support. Both provide bus adapters for the PECI core.

## Risks
Compile-test broadens build coverage but does not guarantee runtime-valid device tree/reset/clock resources. The controller must be paired with top-level PECI support and appropriate DT nodes.

## Test/build signals
Expected symbols are `CONFIG_PECI_ASPEED` and `CONFIG_PECI_NPCM`. Build validation is object generation in `drivers/peci/controller/Makefile`; runtime validation is platform probe of compatible DT nodes.
