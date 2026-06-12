# Research: sources/linux/drivers/staging/most/dim2/Kconfig

## Purpose
This Kconfig file defines the MOST DIM2 MediaLB hardware-dependent module option.

## Important APIs and Data Structures
`config MOST_DIM2` is a tristate option named "DIM2". It depends on `HAS_IOMEM` and `OF`, and its help text documents that it builds the `most_dim2` module for MediaLB connectivity to a network transceiver.

## Control Flow
When selected, the Kconfig symbol enables the DIM2 subdirectory Makefile and compiles the DIM2 platform driver and HAL objects.

## Dependencies
The option requires MMIO access support and Open Firmware/device-tree support. It also sits under the parent MOST components menu, so broader MOST dependencies apply.

## Integration Points
The symbol feeds `drivers/staging/most/dim2/Makefile`, which builds `dim2.o` and `hal.o` into `most_dim2.o`. Runtime integration is through MOST core and platform-device compatible strings.

## Risks
The help text notes that platform-specific support is required. Selecting the module without matching device tree, clocks, interrupts, and platform enable hooks will not create a working interface.

## Test and Build Signals
Build signals include `CONFIG_MOST_DIM2=m/y` producing `most_dim2.o`. Runtime signals include a platform device matching DIM2 compatibles, successful MMIO mapping, IRQ acquisition, and MOST interface registration.
