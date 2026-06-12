# Research: sources/linux/drivers/soc/mediatek/Kconfig

## Purpose
This Kconfig file defines the selectable MediaTek SoC support drivers under the `MediaTek SoC drivers` menu. It controls whether CMDQ, DEVAPC, DVFSRC, INFRACFG, PMIC wrapper, regulator coupler, MMSYS, SVS, and SoC information support are available in a kernel build.

## Important APIs/Data Structures
The primary interface is Kconfig symbols rather than C APIs. `MTK_CMDQ`, `MTK_DEVAPC`, `MTK_DVFSRC`, `MTK_INFRACFG`, `MTK_PMIC_WRAP`, `MTK_REGULATOR_COUPLER`, `MTK_MMSYS`, `MTK_SVS`, and `MTK_SOCINFO` are the exported build-time knobs consumed by the Makefile and by source-level `#ifdef` or dependency logic elsewhere in the kernel.

## Control Flow
The menu is visible only when `ARCH_MEDIATEK || COMPILE_TEST` is true. Individual config entries add dependencies and selected helper subsystems. For example, `MTK_CMDQ` selects mailbox support and `MTK_INFRACFG`; `MTK_MMSYS` depends on `HAS_IOMEM` and allows builds when CMDQ is enabled or absent; `MTK_SOCINFO` defaults to `y` but requires `NVMEM_MTK_EFUSE`.

## Dependencies
The file depends on standard Kconfig dependency resolution. Notable downstream dependencies include `MAILBOX`, `MTK_CMDQ_MBOX`, `REGMAP`, `RESET_CONTROLLER`, `OF`, `REGULATOR`, `NVMEM_MTK_EFUSE`, `NVMEM`, and `SOC_BUS`.

## Integration Points
The symbols defined here map directly to object inclusion in `drivers/soc/mediatek/Makefile`. They also constrain probe availability for platform drivers that match MediaTek device-tree compatibles.

## Risks
Incorrect dependency declarations can produce invalid build combinations. `MTK_DVFSRC` is limited to `ARCH_MEDIATEK`, unlike several other drivers that allow `COMPILE_TEST`, so compile-test coverage differs by driver.

## Test/Build Signals
Build validation should exercise representative configurations: `ARCH_MEDIATEK=y`, `COMPILE_TEST=y`, modular builds for tristate entries, and dependency-disabled cases. The strongest local build signal is that each enabled config symbol should pull in the intended object from the paired Makefile.
