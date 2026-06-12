# Research: sources/linux/drivers/soc/aspeed/Kconfig

## Purpose
Defines ASPEED SoC driver configuration options for LPC control, LPC snooping, UART routing, P2A bridge control, and SoC identification.

## Important APIs/data structures
Symbols are `ASPEED_LPC_CTRL`, `ASPEED_LPC_SNOOP`, `ASPEED_UART_ROUTING`, `ASPEED_P2A_CTRL`, and `ASPEED_SOCINFO`. The register-facing drivers select `REGMAP` and `MFD_SYSCON`; `ASPEED_SOCINFO` selects `SOC_BUS`.

## Control flow
The ASPEED menu is visible when `ARCH_ASPEED || COMPILE_TEST`. Individual options default to `ARCH_ASPEED` and apply their selected helper subsystems.

## Dependencies
Depends on ASPEED architecture support or compile testing, syscon/regmap for register access drivers, and SoC bus for identification.

## Integration points
The symbols map to object selection in `drivers/soc/aspeed/Makefile`. They control availability of BMC host-interface drivers and SoC metadata.

## Risks
The drivers expose user-visible ABIs; enabling them on real systems should match DT hardware descriptions. Duplicate `default ARCH_ASPEED` appears in `ASPEED_SOCINFO`, which is harmless but redundant.

## Test/build signals
ASPEED defconfigs and `COMPILE_TEST` builds with all symbols enabled validate configuration dependencies.
