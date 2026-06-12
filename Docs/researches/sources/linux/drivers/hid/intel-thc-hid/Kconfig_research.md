# Research: sources/linux/drivers/hid/intel-thc-hid/Kconfig

## Purpose
Adds kernel configuration entries for Intel Touch Host Controller HID support and its QuickSPI/QuickI2C protocol drivers.

## Important APIs/data structures
Defines `CONFIG_INTEL_THC_HID`, `CONFIG_INTEL_QUICKSPI`, and `CONFIG_INTEL_QUICKI2C`. The base THC option is tristate, depends on `X86_64 && PCI` menu scope plus `ACPI`, and selects `SGL_ALLOC`. QuickSPI and QuickI2C depend on the base THC option.

## Control flow
Kconfig selection gates whether the base THC module and protocol modules are compiled. Users can build them built-in, modular, or disabled.

## Dependencies
Depends on Linux Kconfig, x86_64 PCI/ACPI platforms, and the base THC driver for both protocol drivers.

## Integration points
Referenced by the local Makefile to include `intel-thc.o`, `intel-quickspi.o`, and `intel-quicki2c.o`. Help text describes hardware protocol coverage.

## Risks
If `INTEL_THC_HID` is disabled, protocol drivers cannot be selected. The menu excludes non-x86_64 and non-PCI builds. Missing dependency declarations here would surface as unresolved symbols at build time.

## Test/build signals
Signals are Kconfig visibility, successful `olddefconfig/menuconfig`, and module builds for the three tristate options.
