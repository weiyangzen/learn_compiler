# Research: sources/linux/drivers/bus/fsl-mc/Kconfig
## Purpose
This Kconfig file defines the configuration entry points for the Freescale/NXP Management Complex bus subsystem. It controls whether the DPAA2 fsl-mc infrastructure is built at all and whether the optional userspace MC device interface is included.

## Important APIs/Data Structures
The key symbols are `FSL_MC_BUS` and `FSL_MC_UAPI_SUPPORT`. `FSL_MC_BUS` enables the core bus infrastructure that discovers MC objects and binds them to drivers. `FSL_MC_UAPI_SUPPORT` layers userspace interrogation and object-management support on top of the core bus.

## Control Flow
There is no runtime control flow here; Kconfig selection resolves build-time inclusion. Enabling `FSL_MC_BUS` causes the `drivers/bus/fsl-mc/` subtree to be built through the parent Makefile. Enabling `FSL_MC_UAPI_SUPPORT` additionally compiles the userspace support object that exposes MC device files.

## Dependencies
`FSL_MC_BUS` depends on device tree plus either Layerscape architecture or a constrained set of COMPILE_TEST architectures, and it selects `GENERIC_MSI_IRQ`. `FSL_MC_UAPI_SUPPORT` depends directly on `FSL_MC_BUS`.

## Integration Points
This file is sourced from the top-level `drivers/bus/Kconfig`, and its symbols are consumed by `drivers/bus/fsl-mc/Makefile`. The dependency on `GENERIC_MSI_IRQ` signals that the bus expects MSI-based interrupt handling to be available for its object and resource-pool model.

## Risks
Because `FSL_MC_UAPI_SUPPORT` builds userspace-visible control paths, toggling it changes not just kernel internals but external management capabilities. Incorrect dependency expressions could also expose the subsystem on architectures that compile but do not satisfy the DPAA2 runtime assumptions.

## Test/Build Signals
The direct build signal is whether enabling `FSL_MC_BUS` pulls in `mc-bus-driver.o` and enabling `FSL_MC_UAPI_SUPPORT` adds `fsl-mc-uapi.o`. `menuconfig` visibility on supported architectures is another useful validation signal for the dependency expressions.
