# Research: sources/linux/drivers/scsi/aic94xx/Kconfig

## Purpose
This Kconfig fragment exposes the Adaptec AIC94xx SAS/SATA PCI-X host adapter driver and its debug-build option to the kernel configuration system.

## Important APIs/data structures
`config SCSI_AIC94XX` is a tristate option labeled "Adaptec AIC94xx SAS/SATA support". It depends on `PCI` and `HAS_IOPORT`, selects `SCSI_SAS_LIBSAS` and `FW_LOADER`, and documents support for Adaptec AIC94xx 3Gb/s SAS/SATA 64-bit PCI-X adapters. `config AIC94XX_DEBUG` is a boolean option depending on `SCSI_AIC94XX`, defaulting to `y`, that compiles debug logging paths.

## Control flow
There is no runtime flow. At configuration time, enabling `SCSI_AIC94XX` pulls in libsas and firmware-loader support; enabling `AIC94XX_DEBUG` later controls Makefile compiler flags and debug-only functions.

## Dependencies
The driver cannot be selected without PCI and I/O port support. It depends functionally on the SCSI SAS libsas stack and kernel firmware loader, both selected here so the driver implementation can call libsas registration and firmware-loading APIs.

## Integration points
The top-level SCSI Kconfig includes this fragment, and `CONFIG_SCSI_AIC94XX` drives object inclusion in the local Makefile. `CONFIG_AIC94XX_DEBUG` drives `ASD_DEBUG`/`ASD_ENTER_EXIT` defines, which affect `aic94xx.h`, `aic94xx_dump.h`, and debug code compilation.

## Risks
`AIC94XX_DEBUG` defaults to enabled, which increases logging and includes larger debug-dump code unless distributors override it. The `HAS_IOPORT` dependency is conservative for an implementation that prefers memory-mapped I/O but still has I/O-port fallback. If libsas or firmware loader semantics change, this Kconfig selection is the first integration contract.

## Test/build signals
Configuration tests should verify module and built-in builds for `SCSI_AIC94XX`, dependency selection of `SCSI_SAS_LIBSAS` and `FW_LOADER`, and both debug and non-debug compile paths. A negative config test should ensure the option is unavailable when PCI or I/O port support is absent.
