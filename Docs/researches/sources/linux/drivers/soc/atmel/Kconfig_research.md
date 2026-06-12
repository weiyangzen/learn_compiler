# Research: sources/linux/drivers/soc/atmel/Kconfig

## Purpose
Defines Atmel/Microchip AT91 SoC driver configuration options for SoC identification and Special Function Register support.

## Important APIs/data structures
Symbols are `AT91_SOC_ID` and `AT91_SOC_SFR`. `AT91_SOC_ID` is a bool that defaults to `ARCH_AT91`; `AT91_SOC_SFR` is tristate and can build the SFR nvmem driver as module `sfr`.

## Control flow
Kconfig evaluates dependencies on `ARCH_AT91 || COMPILE_TEST`, applies defaults, and exposes help text for configuration tools.

## Dependencies
Depends on AT91 architecture support or compile testing. The C drivers themselves depend on SoC bus, syscon/regmap, and nvmem interfaces.

## Integration points
The symbols map to object selection in `drivers/soc/atmel/Makefile` and control AT91 identity publication and SFR serial-number access.

## Risks
Too-broad compile-test exposure could reveal missing cross-architecture guards; too-narrow dependencies would hide useful platform drivers.

## Test/build signals
AT91 defconfig and compile-test builds validate Kconfig behavior. Module builds should produce `sfr.ko` when `AT91_SOC_SFR=m`.
