# Research: sources/linux/drivers/pci/pwrctrl/Kconfig

## Purpose

This Kconfig file defines build-time symbols for the PCI power-control subsystem and its provider drivers. It also preserves deprecated compatibility symbols that map old `pwrctl` names to the newer `pwrctrl` symbols.

## Important APIs and Data Structures

- `HAVE_PWRCTRL` is a boolean capability flag.
- `PCI_PWRCTRL` is the core tristate selected by provider drivers.
- `PCI_PWRCTRL_PWRSEQ` enables the generic power-sequencing wrapper and selects `POWER_SEQUENCING`.
- `PCI_PWRCTRL_GENERIC` enables the generic PCI slot/endpoint power-control driver and selects both `POWER_SEQUENCING` and `PCI_PWRCTRL`.
- `PCI_PWRCTRL_TC9563` enables the TC9563 switch driver, depends on `I2C`, selects `PCI_PWRCTRL`, and defaults to module on Qualcomm architectures.
- Deprecated `HAVE_PWRCTL` and `PCI_PWRCTL_PWRSEQ` select the corresponding new symbols.

## Control Flow

There is no runtime control flow. Kconfig dependency resolution selects the shared core whenever a concrete provider is enabled. The generic and pwrseq providers also select the power sequencing framework. The TC9563 provider is only visible/buildable when I2C support exists.

## Dependencies

The file depends on Kconfig symbols from PCI, I2C, power sequencing, and architecture configuration. The provider symbols determine which objects are emitted by the companion Makefile.

## Integration Points

Provider driver Kconfig selections feed directly into `drivers/pci/pwrctrl/Makefile`. Host controller or platform builds can enable these symbols to make OF-created pwrctrl platform devices bind to provider drivers. Deprecated symbols allow older configuration fragments to keep selecting the new implementation.

## Risks

Because `PCI_PWRCTRL` has no prompt here, it is intended to be selected rather than chosen directly. Missing `POWER_SEQUENCING` selection would break generic/pwrseq builds, while missing `I2C` dependency would break TC9563 builds. Deprecated symbols can mask stale config names, so future cleanup should coordinate with downstream configs.

## Test and Build Signals

Build signals are object selection under different `.config` combinations: core only when selected, pwrseq and generic bringing in power sequencing, and TC9563 requiring I2C. Kconfig tests should verify old `PCI_PWRCTL_PWRSEQ` still enables `PCI_PWRCTRL_PWRSEQ` and that `PCI_PWRCTRL_TC9563=m` is the default on `ARCH_QCOM` with I2C available.
