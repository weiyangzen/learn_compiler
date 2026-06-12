# Research: sources/linux/drivers/gpu/host1x/dev.c

## Purpose
Implements the host1x platform driver, SoC match tables, MMIO accessors, IOMMU setup, virtualization table programming, runtime PM, and module registration.

## Important APIs/data structures
Exports register helpers (`host1x_sync_readl/writel`, channel/common/hypervisor accessors) and `host1x_get_dma_mask()`. Internal `host1x_info` tables describe channels, syncpoints, bases, mlocks, DMA masks, hypervisor/common registers, stream-ID tables, and init hooks for host1x01 through host1x08.

## Control flow
Probe matches OF data, maps VM/hypervisor/common or legacy MMIO resources, gathers syncpoint IRQs, runs the per-SoC init hook to install ops, configures clocks/resets/IOMMU, initializes channels, contexts, syncpoints, interrupts, debugfs, and host1x child devices. Runtime resume enables reset/clock, programs virtualization tables, restores syncpoints, and starts interrupts; suspend stops channels/interrupts, saves syncpoints, and gates reset/clock.

## Dependencies
Depends on platform/OF, clocks, resets, runtime PM, IOMMU/IOVA, DMA masks, tracepoints, host1x bus registration, MIPI driver registration, and all listed host1x core modules.

## Integration points
This is the top-level owner of `struct host1x`, operation tables, per-generation hardware support, and child device population. All channel, syncpoint, interrupt, debug, and context subsystems are initialized from here.

## Risks
Probe unwind order must mirror initialization. IOMMU policy differs by SoC and firewall state, and virtualization table values are security-sensitive for stream ID and VM access. Runtime suspend must avoid reset assertion on SoCs needing secure-world access.

## Test/build signals
Build signals include all OF-compatible variants and config-specific IOMMU paths. Runtime signals are successful probe, child population, PM resume/suspend cycles, IRQ setup, and absence of IOMMU/DMA-mask errors.
