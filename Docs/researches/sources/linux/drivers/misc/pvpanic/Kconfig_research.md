# Research: sources/linux/drivers/misc/pvpanic/Kconfig

## Purpose
Defines configuration switches for the pvpanic common feature and its MMIO and PCI transport drivers.

## Important APIs/Data Structures
Configuration symbols are `PVPANIC`, `PVPANIC_MMIO`, and `PVPANIC_PCI`. `PVPANIC` is a boolean umbrella option; the transport drivers are tristate options gated by platform dependencies.

## Control Flow
Kconfig selection determines whether pvpanic support is available and whether MMIO and/or PCI front-ends are built. `PVPANIC_MMIO` depends on `HAS_IOMEM`, either ACPI or OF, and `PVPANIC`; `PVPANIC_PCI` depends on PCI and `PVPANIC`.

## Dependencies
Depends on kernel Kconfig infrastructure and hardware/firmware subsystems represented by `HAS_IOMEM`, `ACPI`, `OF`, and `PCI`.

## Integration Points
The Makefile consumes these symbols to compile common `pvpanic.o` plus the selected transport object. QEMU-provided devices are the intended runtime integration.

## Risks
Because `PVPANIC` is only an umbrella bool, enabling it alone builds no transport. Users must also select MMIO or PCI support for a usable driver.

## Test/Build Signals
Build matrix should verify disabled, MMIO-only, PCI-only, and both-transport configurations. Menu visibility and dependency enforcement are the primary Kconfig signals.
