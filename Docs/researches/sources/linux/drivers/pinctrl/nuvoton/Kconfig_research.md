# Research: sources/linux/drivers/pinctrl/nuvoton/Kconfig

## Purpose
This Kconfig file declares build-time configuration symbols for Nuvoton pinctrl and GPIO drivers. It covers WPCM450, NPCM7XX, NPCM8XX, and MA35/MA35D1 families, selecting the pinctrl, pinmux, pinconf, GPIO, IRQ-chip, and syscon dependencies each driver needs.

For the MA35 subset, it separates the common library symbol `PINCTRL_MA35` from the SoC-facing `PINCTRL_MA35D1` user-visible option.

## Important APIs and Data Structures
- `config PINCTRL_WPCM450`: tristate option for WPCM450 pinctrl/GPIO support. Selects generic pinctrl groups, generic pinconf, GPIO library, generic GPIO, GPIO IRQ chip, and MFD syscon.
- `config PINCTRL_NPCM7XX`: bool option for NPCM7XX pinctrl/GPIO support.
- `config PINCTRL_NPCM8XX`: tristate option for NPCM8XX pinctrl/GPIO support.
- `config PINCTRL_MA35`: internal bool symbol for the common MA35 pinctrl implementation. It depends on `(ARCH_MA35 || COMPILE_TEST) && OF` and selects generic pinctrl groups, generic pinmux functions, generic pinconf, gpiolib, GPIO generic, GPIO IRQ chip, and MFD syscon.
- `config PINCTRL_MA35D1`: user-visible bool option for the MA35D1 SoC. It selects `PINCTRL_MA35` and carries the MA35D1 help text.

## Control Flow
Kconfig resolution starts from architecture or compile-test availability. If a user enables `PINCTRL_MA35D1`, Kconfig automatically selects `PINCTRL_MA35`, which in turn selects the common framework dependencies used by `pinctrl-ma35.c`.

The resulting configuration symbols are consumed by the Nuvoton `Makefile` to decide which object files are compiled into the kernel.

## Dependencies
- All listed options require Open Firmware support through `OF`.
- MA35 and MA35D1 are gated by `ARCH_MA35 || COMPILE_TEST`.
- MA35 selects `MFD_SYSCON` because the driver obtains the multi-function pin register map through a syscon phandle.
- GPIO IRQ support is selected for drivers that expose GPIO banks with interrupt support.

## Integration Points
- `PINCTRL_MA35` controls compilation of `pinctrl-ma35.o`.
- `PINCTRL_MA35D1` controls compilation of `pinctrl-ma35d1.o` and pulls in the common object through `select PINCTRL_MA35`.
- These symbols integrate with architecture defconfigs, `COMPILE_TEST`, and device-tree based platform probing.

## Risks
- `PINCTRL_MA35` is not user-visible. If another MA35-family SoC file is added, it should select this common symbol rather than duplicate its dependencies.
- `PINCTRL_MA35D1` is bool, not tristate, so MA35D1 support is built-in when enabled. This matches the current source's `arch_initcall()` registration but differs from module-capable Nuvoton entries.
- Missing `MFD_SYSCON` selection would break MA35 probe at runtime; this file correctly selects it for the common MA35 driver.
- Kconfig dependency drift can cause compile-test failures if source files start using APIs not selected here.

## Test and Build Signals
- `COMPILE_TEST=y` should allow MA35D1 build coverage outside `ARCH_MA35`.
- Enabling `PINCTRL_MA35D1=y` should result in both `CONFIG_PINCTRL_MA35=y` and `CONFIG_PINCTRL_MA35D1=y`.
- Build logs should include compilation of both `pinctrl-ma35.o` and `pinctrl-ma35d1.o` when MA35D1 is enabled.
- Configuration review should confirm selected generic pinctrl and GPIO dependencies match APIs used in `pinctrl-ma35.c`.
