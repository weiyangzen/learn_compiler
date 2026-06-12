# Research: sources/linux/drivers/media/pci/cx23885/Kconfig

## Purpose
Defines kernel configuration options for the cx23885 PCIe media driver and the optional Altera FPGA Common Interface module.

## Important APIs/Data Structures
Provides `config VIDEO_CX23885` as a tristate driver option and `config MEDIA_ALTERA_CI` as a tristate module option. It declares dependencies on DVB, V4L2, PCI, I2C, INPUT, SND, and RC core infrastructure, and selects many tuner/frontend/media helper drivers.

## Control Flow
Kconfig evaluation controls whether `cx23885.o` and `altera-ci.o` are built and which supporting frontend/tuner drivers are automatically selected under `MEDIA_SUBDRV_AUTOSELECT`.

## Dependencies
Depends on kernel Kconfig symbols including `DVB_CORE`, `VIDEO_DEV`, `PCI`, `I2C`, `INPUT`, `SND`, `RC_CORE`, and `VIDEO_CX23885` for the Altera CI option.

## Integration Points
Paired with the local `Makefile`, this file controls build inclusion and module names. The Altera option enables the external symbols declared in `altera-ci.h`.

## Risks
Missing selected frontend or tuner symbols can create runtime attach failures even if the main driver builds. `MEDIA_ALTERA_CI` depends on `VIDEO_CX23885`, so standalone CI testing requires the base driver to be enabled.

## Test/Build Signals
Build signals are Kconfig resolution, module build of `cx23885` and optionally `altera-ci`, and successful dependency selection in configured kernels.
