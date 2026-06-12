# Research: sources/linux/drivers/hwspinlock/Kconfig

## Purpose

This Kconfig file defines the generic hardware spinlock framework option and provider-specific driver options for OMAP/TI, Qualcomm, Spreadtrum, STM32, and Allwinner SUN6I hardware spinlock blocks.

## Important APIs/data structures

The key configuration symbol is `HWSPINLOCK`, a boolean menuconfig gate. Provider symbols are `HWSPINLOCK_OMAP`, `HWSPINLOCK_QCOM`, `HWSPINLOCK_SPRD`, `HWSPINLOCK_STM32`, and `HWSPINLOCK_SUN6I`. `HWSPINLOCK_QCOM` selects `MFD_SYSCON` because that driver can use syscon regmaps.

## Control flow

Kconfig evaluation first presents `HWSPINLOCK`. If enabled, it exposes each provider as a tristate option with architecture or `COMPILE_TEST` dependencies. Disabling `HWSPINLOCK` hides all provider choices and prevents the core object from being selected by this Makefile's symbols.

## Dependencies

Provider dependencies are architecture-specific: OMAP/TI SoCs and K3 for OMAP, `ARCH_QCOM` for Qualcomm, `ARCH_SPRD` for Spreadtrum, `MACH_STM32MP157` for STM32, and `ARCH_SUNXI` for SUN6I. Each also allows `COMPILE_TEST`.

## Integration points

The symbols are consumed by `drivers/hwspinlock/Makefile` to build the core and provider objects. They also control whether platform drivers are available to match device-tree nodes for their SoC families.

## Risks

Because `HWSPINLOCK` is a bool while provider drivers are tristate, configuration combinations need care when providers are modules. Missing `MFD_SYSCON` selection for Qualcomm would break its syscon path, which is why it is explicitly selected. Dependencies are intentionally permissive under `COMPILE_TEST`, so build-only configurations may not represent runnable hardware.

## Test/build signals

Build validation should include `HWSPINLOCK=y` with each provider built in and as module where supported, plus `COMPILE_TEST` coverage on non-target architectures. Menu visibility should be checked by toggling the top-level `HWSPINLOCK` option.
