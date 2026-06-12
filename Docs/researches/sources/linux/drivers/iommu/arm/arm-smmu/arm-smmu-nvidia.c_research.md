# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu-nvidia.c

## Purpose

This file implements NVIDIA Tegra integration for the Arm SMMU v1/v2 driver. It supports Tegra SoCs where multiple MMU-500 instances must be programmed identically for interleaved non-isochronous traffic, coordinates with the Tegra memory controller for SID override programming, and applies Tegra-specific translation-cache erratum handling.

## Important APIs/Data Structures

- `struct nvidia_smmu` embeds `struct arm_smmu_device` and adds up to two MMIO base pointers, an instance count, and a `struct tegra_mc *` memory-controller handle.
- `nvidia_smmu_impl` provides custom register access, reset, TLB sync, global fault, context fault, probe-finalize, and context-initialization callbacks.
- `nvidia_smmu_single_impl` provides only probe-finalize and context-initialization hooks for systems with one SMMU instance.
- Register access helpers read from instance 0 but write 32-bit and 64-bit registers to all mapped instances.
- Fault handlers walk all instances and all context banks to report and clear global or context faults.
- `nvidia_smmu_init_context()` limits page-size support to `PAGE_SIZE` on Tegra194 and Tegra234 to avoid stale walk-cache behavior.

## Control Flow

- `nvidia_smmu_impl_init()` reallocates the generic SMMU object into `struct nvidia_smmu`, obtains the Tegra memory controller, records the already-mapped base as instance 0, maps additional MMIO resources up to `MAX_SMMU_INSTANCES`, and selects single-instance or multi-instance callbacks.
- In the multi-instance path, generic Arm SMMU register writes are broadcast to every mapped instance while reads use instance 0.
- `nvidia_smmu_tlb_sync()` writes the sync register and polls every instance's status register until none report `GSACTIVE`, backing off with relax loops and microsecond delays.
- Reset clears global fault status on each instance.
- Global and context fault callbacks iterate all instances, read syndrome/status registers, log rate-limited fault diagnostics, and clear the reported fault bits.
- Probe finalization calls `tegra_mc_probe_device()` for each attached device so the memory controller can set the appropriate SID override.
- Context initialization adjusts the page-size bitmap for affected Tegra194/Tegra234 systems before the io-pgtable is finalized.

## Dependencies

- The file includes Linux bitfield, delay, OF, platform device, slab helpers, Tegra memory-controller APIs, and `arm-smmu.h`.
- It depends on the generic Arm SMMU v1/v2 driver calling implementation callbacks for MMIO access, reset, TLB sync, fault handling, probe finalization, and context initialization.
- Device-tree compatible checks for `nvidia,tegra186-smmu`, `nvidia,tegra194-smmu`, and `nvidia,tegra234-smmu` are selected from `arm-smmu-impl.c`.
- The Tegra memory controller is obtained through `devm_tegra_memory_controller_get()` and later used through `tegra_mc_probe_device()`.

## Integration Points

- `arm_smmu_impl_init()` hands compatible Tegra SMMUs to `nvidia_smmu_impl_init()`.
- The generic Arm SMMU core uses the returned `smmu.impl` callback table to transparently broadcast MMIO writes and synchronize TLB state across instances.
- Platform resources beyond index 0 provide additional SMMU instance register bases. Instance 0 is mapped by the generic driver.
- Device attach/probe finalization integrates with the Tegra memory controller so stream-ID overrides match the SMMU attachment state.

## Risks

- Multi-instance programming assumes all relevant instances must receive identical writes. Missing an instance or using a single-instance implementation when interleaving is active would desynchronize translation state.
- Reads come only from instance 0, so divergent instance state may be detected only through faults or TLB sync timeouts.
- TLB sync waits for all instances. A stuck or deadlocked instance produces rate-limited timeout errors and can affect every attached device.
- Context fault handling scans every context bank for every instance on a shared interrupt, which is correct for shared lines but can be noisy under repeated faults.
- The Tegra194/Tegra234 page-size limitation is a broad mitigation. Removing it can reintroduce stale walk-cache faults when PMD entries are freed and reused.

## Test/Build Signals

- Build signal: `arm-smmu-nvidia.o` is linked into the Arm SMMU composite target and must compile wherever `CONFIG_ARM_SMMU` is enabled.
- Probe signal: Tegra-compatible systems should obtain a Tegra memory controller and map any extra SMMU instance resources without errors.
- Runtime signal: broadcast register writes should keep multiple instances synchronized, TLB sync should complete without timeout, and global/context fault logs should remain absent during normal DMA.
- Integration signal: device probe finalization should not report memory-controller probe failures for attached clients.
- Erratum signal: Tegra194/Tegra234 contexts should expose only page-size mappings in the adjusted page-size bitmap.
