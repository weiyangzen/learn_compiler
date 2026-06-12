# Research: sources/linux/drivers/pwm/Makefile

## Purpose
This Makefile maps PWM Kconfig symbols to object files. It is the build manifest for the PWM framework core and low-level controller drivers.

## Important APIs/Data Structures
- `obj-$(CONFIG_PWM) += core.o` builds the generic framework.
- Each `obj-$(CONFIG_PWM_...) += pwm-...o` line connects a Kconfig option to one driver object.
- `PWM_DWC_CORE` and `PWM_DWC` are split so shared DesignWare core code and PCI binding code can be built separately.

## Control Flow
The kernel build system expands each `obj-*` assignment based on resolved Kconfig values. Built-in `y` values link into the kernel image, while module `m` values produce loadable modules named after the object base.

## Dependencies
Dependencies are not declared here; they are provided by `Kconfig`. This file depends on symbol names staying synchronized with Kconfig entries and source filenames.

## Integration Points
The Makefile integrates `core.c` with all listed controller drivers. It is also the authoritative link between module names referenced in Kconfig help text and the actual compiled object names.

## Risks
A missing or misspelled object entry silently prevents a Kconfig-enabled driver from building. A stale object entry for a removed source file breaks builds. Helper/core objects such as `pwm-dwc-core.o` must be selected consistently by transport drivers.

## Test/Build Signals
Primary signals are kernel build success under representative configurations: `CONFIG_PWM=y`, individual drivers as `m`, and `COMPILE_TEST` driver builds. Object list audits can confirm the requested files have matching entries: `pwm-ab8500.o`, `pwm-adp5585.o`, `pwm-airoha.o`, `pwm-apple.o`, `pwm-argon-fan-hat.o`, `pwm-atmel*.o`, `pwm-axi-pwmgen.o`, Broadcom drivers, `pwm-clk.o`, `pwm-clps711x.o`, `pwm-crc.o`, `pwm-cros-ec.o`, `pwm-dwc*.o`, and `pwm-ep93xx.o`.
