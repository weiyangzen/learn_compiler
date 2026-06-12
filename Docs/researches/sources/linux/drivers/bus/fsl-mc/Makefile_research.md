# Research: sources/linux/drivers/bus/fsl-mc/Makefile
## Purpose
This Makefile assembles the Freescale/NXP Management Complex bus subsystem. It defines the composite `mc-bus-driver.o` object from the core bus, object APIs, allocator, IRQ/MSI support, and per-object command wrappers, and conditionally adds the userspace support object.

## Important APIs/Data Structures
The important structures are Kbuild object lists. `mc-bus-driver-objs` groups `fsl-mc-bus.o`, `mc-sys.o`, `mc-io.o`, `dpbp.o`, `dpcon.o`, `dprc.o`, `dprc-driver.o`, `fsl-mc-allocator.o`, `fsl-mc-msi.o`, `dpmcp.o`, and `obj-api.o` into one linked bus driver object. `obj-$(CONFIG_FSL_MC_UAPI_SUPPORT) += fsl-mc-uapi.o` adds userspace support separately.

## Control Flow
At build time Kbuild includes `mc-bus-driver.o` when `CONFIG_FSL_MC_BUS` is enabled. The listed constituent objects are always linked together in that case, which means internal symbol relationships across the fsl-mc subsystem are designed around one aggregate driver unit. Optional UAPI support is compiled only when its symbol is enabled.

## Dependencies
This file depends on the symbol definitions from the local Kconfig file and on the existence of each listed source file. It also encodes a structural dependency graph: even the small command-wrapper files (`dpbp.c`, `dpcon.c`, `dpmcp.c`, `dprc.c`) are part of the same bus-driver aggregate when the subsystem is built.

## Integration Points
It is the bridge between `FSL_MC_BUS` / `FSL_MC_UAPI_SUPPORT` and the actual implementation files. Because it aggregates many objects into `mc-bus-driver.o`, it also documents which files are considered part of the mandatory core bus implementation versus optional userspace extras.

## Risks
Any mismatch between this object list and the subsystem's internal symbol expectations can fail late at link time or, worse, silently omit functionality if a file is dropped accidentally. Since the bus driver is aggregated, build issues in any one component can block the whole subsystem even if the feature seems unrelated at a conceptual level.

## Test/Build Signals
The primary signals are successful linkage of `mc-bus-driver.o` when `CONFIG_FSL_MC_BUS=y/m` and separate compilation of `fsl-mc-uapi.o` only when `CONFIG_FSL_MC_UAPI_SUPPORT` is enabled. Auditing this file alongside the local Kconfig file provides a quick consistency check for subsystem composition.
