# Research: sources/linux/drivers/pinctrl/sprd/Kconfig

## Purpose

This Kconfig file defines configuration entries for Spreadtrum pin control drivers. It introduces a common hidden/selected `PINCTRL_SPRD` symbol for the shared Spreadtrum pinctrl core and a visible `PINCTRL_SPRD_SC9860` option for the SC9860 pinctrl driver.

The file controls whether the Spreadtrum pinctrl objects listed in the matching Makefile are built.

## Important APIs/Data Structures

- `config PINCTRL_SPRD` is a tristate symbol without a prompt. It selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `GENERIC_PINMUX_FUNCTIONS`.
- `config PINCTRL_SPRD_SC9860` is a prompted tristate option named `Spreadtrum SC9860 pinctrl driver`.
- `PINCTRL_SPRD_SC9860` depends on `OF` and on either `ARCH_SPRD` or `COMPILE_TEST`.
- `PINCTRL_SPRD_SC9860` selects `PINCTRL_SPRD`, pulling in the common Spreadtrum pinctrl core when the SC9860 driver is enabled.
- Help text documents the purpose of each option at a high level.

## Control Flow

Kconfig evaluation happens at kernel configuration time. Users or defconfigs may enable `PINCTRL_SPRD_SC9860` when dependencies are met. Enabling that symbol selects `PINCTRL_SPRD`, which in turn selects the generic pinmux and pinconf framework dependencies. The resulting configuration symbols drive object inclusion in `sources/linux/drivers/pinctrl/sprd/Makefile`.

There is no runtime control flow in this file.

## Dependencies

The file depends on kernel Kconfig semantics and the existence of symbols `OF`, `ARCH_SPRD`, `COMPILE_TEST`, `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `GENERIC_PINMUX_FUNCTIONS`. It is paired with the local Spreadtrum Makefile, where the same config symbols select object files.

No driver source beyond the listed Kconfig and Makefile is researched here.

## Integration Points

- Integrates with the kernel configuration system by defining Spreadtrum pinctrl symbols.
- Integrates with the local Makefile through `CONFIG_PINCTRL_SPRD` and `CONFIG_PINCTRL_SPRD_SC9860`.
- Integrates with the generic pinctrl subsystem by selecting pinmux and pinconf support.
- The `COMPILE_TEST` dependency allows cross-architecture build coverage even outside `ARCH_SPRD`.

## Risks

- `PINCTRL_SPRD` has no prompt, so it is only enabled by selectors. A new Spreadtrum SoC option must remember to select it.
- If a future SoC driver needs different generic pinctrl dependencies, the common symbol may need updates.
- The visible SC9860 option depends on OF; non-DT platforms cannot enable it through this entry.
- Build coverage depends on `COMPILE_TEST` being used in CI or developer configs.

## Test/Build Signals

- `CONFIG_PINCTRL_SPRD_SC9860=m` should imply `CONFIG_PINCTRL_SPRD=m` or compatible tristate propagation and build both objects.
- `CONFIG_PINCTRL_SPRD_SC9860=y` should select the common generic pinctrl support symbols.
- `ARCH_SPRD` builds and `COMPILE_TEST` builds should both be able to expose the SC9860 option when `OF` is enabled.
- Menuconfig should show only the SC9860 prompt, not the common helper symbol as a standalone user choice.
