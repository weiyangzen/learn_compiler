# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu-impl.c

## Purpose

This file collects implementation and integration quirks for the Arm SMMU v1/v2 driver. It selects model-specific and platform-specific `arm_smmu_impl` callbacks for Calxeda secure register layout, Cavium erratum handling, Arm MMU-500 reset behavior, Marvell MMU-500 access quirks, NVIDIA Tegra integration, and optional Qualcomm implementation support.

## Important APIs/Data Structures

- `struct arm_smmu_impl` instances define callback tables for register access, configuration probing, context initialization, reset, and other vendor hooks consumed by the main Arm SMMU driver.
- `calxeda_impl` redirects selected secure GR0 register offsets through non-secure aliases using `arm_smmu_read_ns()` and `arm_smmu_write_ns()`.
- `struct cavium_smmu` embeds `struct arm_smmu_device` and adds `id_base` so ASID/VMID allocation can be made unique across multiple SMMUs.
- `arm_mmu500_reset()` clears/sets MMU-500 ACR bits and optionally disables the context-bank prefetcher for configured errata.
- `mrvl_mmu500_impl` splits 64-bit MMIO access into high/low 32-bit operations and hides AArch64 page-table formats to avoid Marvell Armada-AP806 erratum exposure.
- `arm_smmu_impl_init()`, `arm_smmu_impl_module_init()`, and `arm_smmu_impl_module_exit()` are the externally visible entry points for implementation selection and optional submodule lifecycle.

## Control Flow

- `arm_smmu_impl_init()` first selects model-specific behavior from `smmu->model`: MMU-500 gets `arm_mmu500_impl`, Cavium SMMUv2 reallocates into `struct cavium_smmu`, and other models proceed without a model hook.
- It then applies platform integration quirks from the device tree: Calxeda secure-config access, NVIDIA Tegra compatible strings, optional Qualcomm support, and Marvell AP806 MMU-500.
- Cavium probing uses a static atomic counter in `cavium_cfg_probe()` to assign a per-SMMU ID base, then `cavium_init_context()` offsets stage-2 VMIDs or stage-1 ASIDs by that base.
- MMU-500 reset reads ID7 and sACR, clears `CACHE_LOCK` on r2p0+, enables bypass TLB allocation bits, and optionally iterates context banks to clear `ACTLR.CPRE`.
- Marvell probing clears AArch64 format feature bits so the driver avoids 64-bit page-table format use on the affected interconnect.
- Module init/exit simply delegates to Qualcomm module hooks when Qualcomm support is compiled in.

## Dependencies

- The file includes Linux bitfield and OF helpers plus `arm-smmu.h` for v1/v2 driver structures, register definitions, model IDs, feature flags, and callback types.
- It depends on `arm-smmu-nvidia.c` for `nvidia_smmu_impl_init()` because the Makefile links NVIDIA support into the same composite object.
- Optional Qualcomm support is guarded with `CONFIG_ARM_SMMU_QCOM`.
- MMU-500 prefetcher handling is guarded by `CONFIG_ARM_SMMU_MMU_500_CPRE_ERRATA`.

## Integration Points

- The main Arm SMMU v1/v2 driver calls `arm_smmu_impl_init()` after basic device allocation so this file can replace or decorate the implementation before full probe.
- Callback tables installed here change low-level MMIO accessors, reset behavior, feature probing, and context initialization without changing the generic core.
- NVIDIA-compatible devices are handed to `nvidia_smmu_impl_init()` for multi-instance Tegra behavior and memory-controller coordination.
- Qualcomm module init/exit hooks let optional Qualcomm code participate in the `arm_smmu` composite module lifecycle.

## Risks

- Implementation selection order matters. Model-specific hooks are set before platform hooks so later integration quirks can replace or inherit behavior.
- `devm_krealloc()` changes the allocation size and returns a new embedded base object for Cavium and NVIDIA paths. Callers must use the returned pointer.
- Cavium ASID/VMID offsetting relies on a process-wide atomic counter and the number of context banks; incorrect sizing risks identifier collisions.
- MMU-500 reset writes global and context-bank registers whose behavior may depend on secure firmware state, especially `SACR.CACHE_LOCK`.
- Marvell access splitting and feature masking must stay aligned; enabling a format that needs unavailable 64-bit access would break affected hardware.

## Test/Build Signals

- Build signal: the file should link with the generic Arm SMMU target and resolve NVIDIA support unconditionally, with Qualcomm references only under config guards.
- Probe signal: Cavium systems should log the erratum 27704 workaround notice, and MMU-500 systems should complete reset without context-bank prefetcher warnings.
- Runtime signal: Calxeda systems should access non-secure aliases for selected GR0 registers, Marvell AP806 systems should avoid AArch64 format features, and NVIDIA systems should return the NVIDIA implementation object.
- Configuration signal: enabling `CONFIG_ARM_SMMU_MMU_500_CPRE_ERRATA` should add ACTLR prefetcher clearing during MMU-500 reset.
