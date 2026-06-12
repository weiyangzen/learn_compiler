# Research: sources/linux/drivers/vfio/platform/reset/Kconfig

## Purpose
This Kconfig file defines optional, deprecated VFIO platform reset handlers for specific device compatibles: Calxeda XGMAC, AMD XGBE, and Broadcom FlexRM.

## Important APIs/data structures
The symbols are `VFIO_PLATFORM_CALXEDAXGMAC_RESET`, `VFIO_PLATFORM_AMDXGBE_RESET`, and `VFIO_PLATFORM_BCMFLEXRM_RESET`. All are tristate reset modules and exist only inside `if VFIO_PLATFORM`.

## Control flow
When generic VFIO platform support is enabled, users may enable individual reset modules. The Broadcom FlexRM reset option additionally depends on `ARCH_BCM_IPROC || COMPILE_TEST` and defaults to `ARCH_BCM_IPROC`.

## Dependencies
The whole file depends on `VFIO_PLATFORM` through the enclosing conditional. The reset drivers also depend on the common reset registration API from `vfio_platform_private.h` and on platform device compatible matching at runtime.

## Integration points
The symbols are consumed by `drivers/vfio/platform/reset/Makefile` to build reset modules. At runtime those modules register handlers with the VFIO platform reset list using the `module_vfio_reset_handler()` macro.

## Risks
All options are marked deprecated in their prompts or runtime messages. Because the symbols are under `VFIO_PLATFORM`, they do not support AMBA-only builds. Device assignment relying on these reset modules may break when the deprecated handlers are removed.

## Test/build signals
Expected signals are menuconfig visibility only when `VFIO_PLATFORM` is enabled, `VFIO_PLATFORM_BCMFLEXRM_RESET` defaulting on Broadcom iProc builds, and reset module objects being emitted when the tristate options are selected.
