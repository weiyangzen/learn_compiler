# Research: sources/linux/drivers/vfio/pci/mlx5/Makefile

## Purpose
This Makefile builds the mlx5 VFIO PCI variant driver.

## Important APIs and Data Structures
It emits `mlx5-vfio-pci.o`, composed from `main.o` and `cmd.o`, when `CONFIG_MLX5_VFIO_PCI` is enabled.

## Control Flow
Kbuild links the main driver and command helper objects together as a built-in or module according to the tristate setting.

## Dependencies
The controlling symbol depends on `MLX5_CORE` and selects `VFIO_PCI_CORE` and `IOMMUFD_DRIVER`. The referenced source files provide runtime behavior outside this work item.

## Integration Points
The object is reached through the parent VFIO PCI Makefile and supplies the mlx5-specific VFIO PCI variant implementation.

## Risks
The Makefile assumes both `main.o` and `cmd.o` are always required. Any optional migration or command split would need new conditional object rules.

## Test and Build Signals
Expected signals are successful `mlx5-vfio-pci.o` linking with both objects and omission when `CONFIG_MLX5_VFIO_PCI` is disabled.
