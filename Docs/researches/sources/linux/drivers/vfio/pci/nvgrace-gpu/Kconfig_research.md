# Research: sources/linux/drivers/vfio/pci/nvgrace-gpu/Kconfig

## Purpose
This Kconfig file defines the build option for the NVIDIA Grace Hopper/Grace Blackwell GPU VFIO PCI driver.

## Important APIs/Data Structures
- `config NVGRACE_GPU_VFIO_PCI` is a tristate option.
- It depends on `ARM64` or `COMPILE_TEST && 64BIT`.
- It selects `VFIO_PCI_CORE`.

## Control Flow
The option lets the driver be built in, built as a module, or disabled. When enabled, it pulls in the generic VFIO PCI core support needed by `main.c`.

## Dependencies
The driver is architecture-constrained because it targets coherent GPU memory on NVIDIA Grace platforms, while still allowing 64-bit compile-test coverage.

## Integration Points
This Kconfig symbol controls the `obj-$(CONFIG_NVGRACE_GPU_VFIO_PCI)` line in the sibling Makefile and makes the driver visible from the larger VFIO PCI Kconfig menu.

## Risks
The dependency expression limits accidental builds on unsupported 32-bit or unrelated architectures. If platform support broadens, this file must be updated with the actual memory and mapping assumptions in mind.

## Test/Build Signals
Build validation is selecting `NVGRACE_GPU_VFIO_PCI=m` or `=y` on arm64 or 64-bit compile-test and seeing the `nvgrace-gpu-vfio-pci` object compile with `VFIO_PCI_CORE`.
