# Research: sources/linux/drivers/vfio/pci/nvgrace-gpu/Makefile

## Purpose
This Makefile wires the NVGrace GPU VFIO PCI module into the kernel build.

## Important APIs/Data Structures
- `obj-$(CONFIG_NVGRACE_GPU_VFIO_PCI) += nvgrace-gpu-vfio-pci.o`
- `nvgrace-gpu-vfio-pci-y := main.o`

## Control Flow
When the Kconfig symbol is enabled, Kbuild creates the `nvgrace-gpu-vfio-pci` module or built-in object from `main.o`.

## Dependencies
It depends on the sibling Kconfig symbol and on `main.c` providing all implementation units for the module.

## Integration Points
This file is the build bridge from the VFIO PCI directory hierarchy to the NVIDIA Grace GPU driver implementation.

## Risks
The module currently has a single translation unit. Adding files later requires updating this Makefile or those sources will not be built.

## Test/Build Signals
A successful kernel build with `CONFIG_NVGRACE_GPU_VFIO_PCI` enabled should produce `drivers/vfio/pci/nvgrace-gpu/nvgrace-gpu-vfio-pci.o` and, for modular builds, `nvgrace-gpu-vfio-pci.ko`.
