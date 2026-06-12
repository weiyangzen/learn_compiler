# Research: sources/linux/sound/soc/sunxi/Kconfig

## Purpose

This Kconfig fragment defines the ALSA SoC build-time configuration menu for Allwinner Sunxi audio drivers. It gates codec, I2S, S/PDIF, analog-control, DMIC, and helper regmap drivers behind SoC architecture dependencies and selects common helper subsystems.

## Important APIs/data structures

- The top-level `menu "Allwinner"` is visible when `ARCH_SUNXI` or `COMPILE_TEST` is enabled.
- `SND_SUN4I_CODEC` enables the A10-family internal codec driver and selects `SND_SOC_GENERIC_DMAENGINE_PCM` and `REGMAP_MMIO`.
- `SND_SUN8I_CODEC` enables the sun8i digital codec path with OF, SoC/common-clock dependencies, and `REGMAP_MMIO`.
- `SND_SUN8I_CODEC_ANALOG` and `SND_SUN50I_CODEC_ANALOG` enable analog-control components and select `SND_SUN8I_ADDA_PR_REGMAP`.
- `SND_SUN4I_I2S` enables the A10-family I2S controller and selects DMA engine PCM plus MMIO regmap.
- `SND_SUN4I_SPDIF` enables the A10-family S/PDIF controller, depends on OF, and selects DMA engine PCM plus MMIO regmap.
- `SND_SUN50I_DMIC` enables the H6-family DMIC controller and selects DMA engine PCM.
- `SND_SUN8I_ADDA_PR_REGMAP` is a helper tristate selected by analog codec drivers and selects base `REGMAP`.

## Control flow

There is no runtime control flow. During kernel configuration, these symbols decide which source files under the Sunxi sound directory are built. `select` statements pull in support libraries needed by the selected drivers, while `depends on` statements constrain options to compatible architectures, device-tree support, or compile-test builds.

## Dependencies

Dependencies include `ARCH_SUNXI`, `COMPILE_TEST`, `OF`, `MACH_SUN8I`, `ARM64`, `COMMON_CLK`, `SND_SOC_GENERIC_DMAENGINE_PCM`, `REGMAP_MMIO`, and `REGMAP`. The fragment is consumed by the parent sound/soc build system.

## Integration points

The symbol names connect directly to `sources/linux/sound/soc/sunxi/Makefile`: `CONFIG_SND_SUN4I_CODEC` builds `sun4i-codec.o`, `CONFIG_SND_SUN4I_I2S` builds `sun4i-i2s.o`, `CONFIG_SND_SUN4I_SPDIF` builds `sun4i-spdif.o`, and so on. Device-tree compatible strings in the drivers provide the runtime binding side once the objects are built.

## Risks

- Missing `select` dependencies can produce link or compile failures when a driver uses DMA engine PCM or regmap helpers.
- Overly narrow `depends on` rules can hide drivers from valid SoC builds; overly broad rules can expose drivers where required infrastructure is unavailable.
- Analog-control options depend on the shared ADDA PR regmap helper; removing the select would break probe for those components.

## Test/build signals

Configuration tests should verify that each Sunxi audio option appears under `ARCH_SUNXI` and under `COMPILE_TEST`. Build signals are that enabling each option produces the expected object from the Makefile and that selected helper symbols are enabled automatically.
