# Research: sources/linux/drivers/vfio/pci/mlx5/Kconfig

## Purpose
This Kconfig file enables the mlx5 VFIO PCI variant driver with migration support.

## Important APIs and Data Structures
It defines `MLX5_VFIO_PCI`, depends on `MLX5_CORE`, selects `VFIO_PCI_CORE`, and selects `IOMMUFD_DRIVER`.

## Control Flow
When mlx5 core support is present, selecting this tristate causes the local Makefile to build the mlx5 VFIO PCI variant objects.

## Dependencies
Dependencies include the mlx5 core driver stack, vfio-pci-core, and IOMMUFD driver support.

## Integration Points
The symbol builds a VFIO PCI variant that adds migration support for mlx5 devices and plugs into the parent VFIO PCI Makefile.

## Risks
Migration support requires both mlx5 core facilities and IOMMUFD integration; disabling either should prevent the option from producing a broken driver.

## Test and Build Signals
Signals include menu availability with `MLX5_CORE`, `IOMMUFD_DRIVER` selection, and successful build of the mlx5 variant object set.
