# Research: sources/linux/drivers/vfio/pci/hisilicon/Kconfig

## Purpose
This Kconfig file enables the HiSilicon ACC VFIO PCI variant driver.

## Important APIs and Data Structures
It defines `HISI_ACC_VFIO_PCI`, selects `VFIO_PCI_CORE`, and describes support for HiSilicon ACC devices through VFIO.

## Control Flow
The option is visible on ARM64 or 64-bit compile-test builds, requires PCI MSI and several HiSilicon crypto accelerator drivers, and controls the local Makefile.

## Dependencies
Dependencies include `PCI_MSI`, `CRYPTO_DEV_HISI_QM`, `CRYPTO_DEV_HISI_HPRE`, `CRYPTO_DEV_HISI_SEC2`, and `CRYPTO_DEV_HISI_ZIP`.

## Integration Points
The symbol builds the driver that handles SEC, HPRE, and ZIP VFs, using vfio-pci-core and optional live migration support through HiSilicon QM PF state.

## Risks
The dependency set is strict because the driver calls PF-driver accessors and QM helpers. Enabling without matching accelerator drivers would break symbols or migration behavior.

## Test and Build Signals
Signals include menu availability on supported arches, build success with all crypto dependencies, and absence when PCI MSI or required accelerator drivers are disabled.
