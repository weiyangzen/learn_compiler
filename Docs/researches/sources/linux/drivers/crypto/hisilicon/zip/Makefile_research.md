# Research: sources/linux/drivers/crypto/hisilicon/zip/Makefile

## Purpose
This Makefile fragment declares the build artifact for the HiSilicon ZIP accelerator driver and lists the source objects that compose it.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_HISI_ZIP) += hisi_zip.o` enables the ZIP driver when the corresponding config symbol is selected.
- `hisi_zip-objs = zip_main.o zip_crypto.o dae_main.o` aggregates the PCI/core driver, crypto algorithm layer, and optional DAE support layer into one module/object.

## Control Flow
- Build control is conditional on `CONFIG_CRYPTO_DEV_HISI_ZIP`. When enabled, Kbuild links `zip_main.o`, `zip_crypto.o`, and `dae_main.o` into `hisi_zip.o`.

## Dependencies
- Depends on the ZIP implementation being split exactly across `zip_main.c`, `zip_crypto.c`, and `dae_main.c`.
- Depends on the existence of the `CONFIG_CRYPTO_DEV_HISI_ZIP` Kconfig symbol defined elsewhere.

## Integration Points
- Ties together the PCI/device-management path in `zip_main.c`, the crypto registration and request execution path in `zip_crypto.c`, and the DAE error/algorithm extension path in `dae_main.c`.
- The resulting object exposes both kernel crypto algorithms and optional UACCE/user-space accelerator functionality implemented in the linked sources.

## Risks
- Omitting any of the three objects would break either crypto registration, PF/VF device management, or DAE support.
- Build drift can occur if source files are renamed or responsibilities are split further without updating this list.

## Test/Build Signals
- Build success is visible when `hisi_zip.o` links and exports the ZIP PCI driver and crypto callbacks.
- Link errors around `hisi_dae_*` or `hisi_zip_*` symbols would directly indicate a mismatch between this object list and inter-file dependencies.

