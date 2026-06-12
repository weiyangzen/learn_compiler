# Research: sources/linux/arch/arm/mach-qcom/Kconfig

## Purpose
Defines the top-level ARM Qualcomm machine-family menu and one local platform option for shared-memory reservation.

## Important APIs/Data Structures
- `menuconfig ARCH_QCOM` gates the entire machine directory on `ARCH_MULTI_V7`.
- `config ARCH_QCOM_RESERVE_SMEM` adds a platform-specific low-memory reservation toggle.
- The menu selects common infrastructure such as `ARM_GIC`, `ARM_AMBA`, `CLKSRC_QCOM`, `PINCTRL`, and `QCOM_SCM` when SMP is enabled.

## Control Flow
This file is declarative. Choosing `ARCH_QCOM` pulls in the common Qualcomm dependencies, and enabling `ARCH_QCOM_RESERVE_SMEM` changes early-memory behavior on the listed SoCs.

## Dependencies
Depends on the ARM multi-v7 configuration model and on shared subsystems for interrupt controllers, clocks, pinctrl, and SCM firmware.

## Integration Points
Its symbols control whether `mach-qcom/Makefile` builds local objects and whether other ARM code can rely on Qualcomm-specific support being present.

## Risks
Because it is sparse, most risk is configuration skew: missing selects or stale help text can leave required subsystems out of the build even though the machine menu is enabled.

## Test/Build Signals
Build signals are the visibility of `ARCH_QCOM` in Kconfig and conditional compilation of `platsmp.o` when both `ARCH_QCOM` and `CONFIG_SMP` are enabled.
