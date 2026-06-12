# Research: sources/linux/drivers/vfio/fsl-mc/Kconfig

## Purpose
This Kconfig file exposes VFIO support for Freescale/NXP QorIQ DPAA2 fsl-mc bus devices.

## Important APIs and Data Structures
It defines `VFIO_FSL_MC` as a tristate option inside a menu gated by `FSL_MC_BUS`, and selects `EVENTFD` for interrupt delivery.

## Control Flow
When the fsl-mc bus exists, users can enable `VFIO_FSL_MC`; the symbol drives the local Makefile and the top-level VFIO subdirectory build.

## Dependencies
The direct dependency is `FSL_MC_BUS`. Runtime code also depends on fsl-mc object descriptors, DPRC setup/reset/scan APIs, IRQ allocation, and VFIO core.

## Integration Points
The option integrates fsl-mc Management Complex devices with VFIO so containers and child MC objects can be passed through to userspace.

## Risks
The driver should not be visible without the fsl-mc bus. Enabling it exposes hardware-specific portal command and container reset behavior through VFIO, so fsl-mc support must be complete.

## Test and Build Signals
Build signals include menu visibility with `FSL_MC_BUS`, `vfio-fsl-mc.o` production, and eventfd availability for IRQ support.
