# Research: sources/linux/drivers/pwm/Kconfig

## Purpose
This Kconfig file defines the top-level PWM framework option and the selectable low-level PWM controller drivers. It controls whether the generic PWM core, debug checks, optional GPIO export, and each listed hardware driver are built.

## Important APIs/Data Structures
- `menuconfig PWM` enables generic Pulse-Width Modulation support.
- `PWM_DEBUG` enables additional low-level driver validation and diagnostic messages used by `core.c`.
- `PWM_PROVIDE_GPIO` optionally exposes PWM chips as GPIO chips when waveform operations are available.
- Driver symbols such as `PWM_AB8500`, `PWM_AXI_PWMGEN`, `PWM_DWC_CORE`, and `PWM_DWC` map to source files in the same directory through `Makefile`.

## Control Flow
Kconfig does not execute at runtime, but it defines build-time selection flow. Enabling `PWM` opens the submenu. Each driver option applies platform, bus, MFD, clock, PCI, OF, or `COMPILE_TEST` dependencies. Some options select helpers, for example `PWM_AIROHA` and `PWM_AXI_PWMGEN` select `REGMAP_MMIO`, while `PWM_DWC` selects the hidden `PWM_DWC_CORE`.

## Dependencies
Dependencies encode the expected provider subsystems: MFD parents for AB8500, ADP5585, Atmel HLCDC, and Crystal Cove; platform and OF support for many SoC drivers; PCI for DesignWare; I2C and OF for Argon Fan HAT; and common clock or MMIO capability where required.

## Integration Points
The symbols here integrate directly with `drivers/pwm/Makefile` object selection. They also influence code paths in `core.c` through `CONFIG_PWM_DEBUG`, `CONFIG_PWM_PROVIDE_GPIO`, `CONFIG_OF`, `CONFIG_DEBUG_FS`, and related subsystem options.

## Risks
Incorrect dependencies can either hide a usable driver or allow a compile configuration without required subsystem APIs. Hidden helper options such as `PWM_DWC_CORE` must remain selected by transport-specific drivers so shared code is built when needed. Descriptive help text must stay aligned with module names in `Makefile`.

## Test/Build Signals
Build signals are Kconfig resolution and successful compilation for combinations such as built-in PWM core, loadable chip drivers, and `COMPILE_TEST` architectures. A useful smoke check is that every `PWM_*` driver option in this file has a matching `obj-$(CONFIG_...)` entry when it is intended to produce an object.
