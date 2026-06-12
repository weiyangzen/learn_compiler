# Research: sources/linux/drivers/pinctrl/mediatek/Kconfig

## Purpose
This Kconfig file defines the selectable MediaTek, Airoha, and Ralink pinctrl driver options and their dependency graph. It controls which shared pinctrl frameworks and SoC-specific drivers can be built for a given architecture or compile-test configuration.

## Important APIs/Data Structures
- `EINT_MTK`: tristate support for MediaTek external interrupts, selected by the legacy, Moore, and Paris pinctrl cores.
- `PINCTRL_MTK`, `PINCTRL_MTK_MOORE`, `PINCTRL_MTK_PARIS`, `PINCTRL_MTK_MTMIPS`, and `PINCTRL_MTK_V2`: shared core options used by families of SoC drivers.
- `PINCTRL_AIROHA`: Airoha EN7581/AN7583 driver option selecting pinmux, generic pinconf/group/function helpers, GPIO IRQ chip, and MMIO regmap support.
- SoC options such as `PINCTRL_MT2701`, `PINCTRL_MT2712`, and `PINCTRL_MT6397`: user-visible or defaulted choices that select the appropriate core implementation.

## Control Flow
Kconfig evaluation starts under a menu gated by `ARCH_MEDIATEK || ARCH_AIROHA || RALINK || COMPILE_TEST`. Each SoC option applies architecture, OF, MFD, or platform dependencies, then selects the shared core required by its implementation. Defaults enable likely platform drivers when matching SoC or MFD symbols are active.

## Dependencies
The file depends on kernel Kconfig symbols for architectures and SoCs, including `ARCH_MEDIATEK`, `ARCH_AIROHA`, `RALINK`, ARM/ARM64 machine symbols, MFD support, OF, and `COMPILE_TEST`. It selects generic subsystems such as `PINMUX`, `GENERIC_PINCONF`, `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GPIOLIB`, `GPIOLIB_IRQCHIP`, `IRQ_DOMAIN`, and `REGMAP_MMIO`.

## Integration Points
The Kconfig symbols are consumed by the local `Makefile` to compile shared core objects and individual SoC drivers. The choices also govern whether EINT APIs have real implementations or stubs, which affects pinctrl files that call `mtk_eint_*` helpers.

## Risks
Incorrect `select` relationships can produce link failures or missing runtime features, especially around `EINT_MTK` and `PINCTRL_MTK_V2`. Some symbols are bool while others are tristate, so module/built-in combinations need care. Formatting inconsistency in the `PINCTRL_MT8189` stanza is cosmetic but can hide accidental divergence during future edits.

## Test/Build Signals
Useful build signals include `allmodconfig`, `allyesconfig`, and targeted builds for ARM64 MediaTek, Ralink, Airoha, and `COMPILE_TEST`. Runtime coverage should verify that selected SoC symbols pull in exactly the core object and interrupt support expected by their driver.
