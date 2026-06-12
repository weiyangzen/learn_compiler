# Research: sources/linux/drivers/pmdomain/mediatek/Kconfig

## Purpose
This Kconfig menu exposes MediaTek and Airoha PM-domain drivers under `ARCH_MEDIATEK || COMPILE_TEST`. It defines build-time switches for the legacy SCPSYS driver, the newer SCPSYS generic power-domain driver, the MFlexGraphics GPU power-domain driver, and the Airoha CPU power-domain driver.

## Important APIs/Data Structures
The important symbols are `MTK_SCPSYS`, `MTK_SCPSYS_PM_DOMAINS`, `MTK_MFG_PM_DOMAIN`, and `AIROHA_CPU_PM_DOMAIN`. They encode dependencies and selected subsystems rather than C data structures: genpd, regmap, infracfg, mailbox, common-clk, SMCCC, and optional GPUEB mailbox support.

## Control Flow
Kconfig selection controls which objects the sibling Makefile builds. `MTK_SCPSYS` and `MTK_SCPSYS_PM_DOMAINS` default to `ARCH_MEDIATEK` as built-in booleans. `MTK_MFG_PM_DOMAIN` is also a boolean defaulting to `ARCH_MEDIATEK`. `AIROHA_CPU_PM_DOMAIN` is tristate and defaults to `ARCH_AIROHA`.

## Dependencies
`MTK_SCPSYS` requires OF and selects `REGMAP`, `MTK_INFRACFG`, and genpd when PM is enabled. `MTK_SCPSYS_PM_DOMAINS` requires PM and selects genpd and regmap. `MTK_MFG_PM_DOMAIN` requires PM, OF, and common-clk, selects mailbox and genpd, and implies `MTK_GPUEB_MBOX`. `AIROHA_CPU_PM_DOMAIN` requires `HAVE_ARM_SMCCC` and PM and selects genpd.

## Integration Points
The menu binds high-level kernel configuration to the drivers in `drivers/pmdomain/mediatek/Makefile`. Its help text documents user-visible reasons to enable each driver, especially that MFlexGraphics is required for Mali GPUs on MT8196 and MT6991 and that Airoha CPU performance states are handled by ATF through SMC.

## Risks
Because three MediaTek choices are booleans with `default ARCH_MEDIATEK`, platform builds can include drivers even when the DT lacks matching nodes. Missing selected dependencies would surface as link/build failures. Misconfiguring `AIROHA_CPU_PM_DOMAIN` as a module requires the Makefile's Thumb2/Clang ftrace mitigation to remain effective.

## Test/Build Signals
Useful signals are `scripts/config` or `.config` showing the expected symbols, Makefile object inclusion, and successful `drivers/pmdomain/mediatek/` compilation under both native MediaTek and `COMPILE_TEST` configurations. Dependency checks should reject impossible combinations, such as Airoha without SMCCC.
