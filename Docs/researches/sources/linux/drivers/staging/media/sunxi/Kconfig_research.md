# Research: sources/linux/drivers/staging/media/sunxi/Kconfig

## Purpose
This Kconfig file defines the top-level staging media menu gate for Allwinner sunXi video devices.

## Important APIs/Data Structures
- `config VIDEO_SUNXI` is a boolean menu option depending on `ARCH_SUNXI || COMPILE_TEST`.
- When enabled, it sources the Cedrus and Sun6i ISP child Kconfig files.

## Control Flow
Kconfig evaluation first asks whether Allwinner sunXi media device options should be shown. If `VIDEO_SUNXI` is disabled, the child driver prompts are skipped entirely.

## Dependencies
The only direct dependency is architecture or compile-test coverage. Actual driver dependencies are delegated to the child Kconfig files.

## Integration Points
This file is part of the staging media Kconfig hierarchy and controls visibility for `VIDEO_SUNXI_CEDRUS` and `VIDEO_SUN6I_ISP`.

## Risks
Because this option is only a menu gate and does not build code itself, users may misunderstand it as enabling drivers. Removing or misplacing source lines would hide child drivers from configuration.

## Test/Build Signals
`menuconfig` should show the top-level Allwinner sunXi family video devices option on Sunxi or COMPILE_TEST builds, and enabling it should expose Cedrus and Sun6i ISP choices.
