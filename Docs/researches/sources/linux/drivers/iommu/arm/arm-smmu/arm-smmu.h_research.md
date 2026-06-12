# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu.h

## Purpose

This header is the shared register, bitfield, structure, and helper definition file for the ARM SMMUv1/v2 driver family. It defines the architectural register map, feature flags, context/domain structures, implementation hook table, accessors, and exported helpers used by the generic and vendor-specific ARM SMMU code.

## Important APIs/Data Structures

- Register macros cover global configuration/ID/fault/TLB registers, stream mapping registers, context-bank registers, fault status bits, and Qualcomm graphics PRR addresses.
- `struct arm_smmu_device` is the central hardware state: MMIO base, feature flags, model/version, implementation hooks, context banks, stream mappings, clocks, interrupts, and `iommu_device`.
- `struct arm_smmu_domain`, `struct arm_smmu_cfg`, and `struct arm_smmu_cb` represent a Linux IOMMU domain, context-bank programming state, and computed TTBR/TCR/MAIR values.
- `struct arm_smmu_impl` is the vendor hook table for custom register access, probe, reset, context init, TLB sync, fault handlers, S2CR/SCTLR writes, context-bank allocation, and probe finalization.
- Inline helpers convert io-pgtable config to SMMU TCR/TCR2/VTCR values and wrap relaxed MMIO reads/writes through implementation hooks.

## Control Flow

The header itself has no runtime flow, but its helpers shape runtime behavior. Generic code computes TCR/VTCR fields from io-pgtable configs before programming context banks. MMIO helpers first check `smmu->impl` for vendor read/write overrides and otherwise access calculated SMMU pages directly. Macros map global and context-bank page indices to the correct register page. Bitmap allocation helpers are used by generic and Qualcomm code to assign context banks.

## Dependencies

The file depends on core Linux headers for atomics, bitfields, clocks, devices, io-pgtable, IOMMU core, IRQ return types, mutexes, spinlocks, and fixed-width integer types. It provides declarations for implementation modules including generic, NVIDIA, and Qualcomm init/exit functions.

## Integration Points

- `arm-smmu.c` uses nearly every structure and register macro here.
- `arm-smmu-qcom.c` and `arm-smmu-qcom-debug.c` consume implementation hooks, register definitions, context-bank helpers, and fault-info helpers.
- `qcom_iommu.c` reuses ARM SMMU context-bank register definitions and TCR helpers for Qualcomm secure IOMMU context programming.
- Vendor implementation files plug into the generic core by filling `struct arm_smmu_impl`.

## Risks

This header encodes hardware ABI details; incorrect bit masks or register offsets can break many implementations. The accessors deliberately allow implementation-specific overrides, so callers must use them rather than direct MMIO when accessing SMMU architectural pages. The TTBR1 quirk path in `arm_smmu_lpae_tcr()` shifts TCR fields and disables TTBR0, which is essential for Adreno split page tables but dangerous if applied to the wrong domain. `ARM_SMMU_MAX_CBS` bounds bitmap allocation and any code indexing context banks must respect it.

## Test/Build Signals

Primary signals are compile-time: all ARM SMMU users must build with consistent structure definitions and macro names. Runtime validation appears through the dependent drivers: correct ID register decoding, context-bank programming, fault decoding, TLB invalidation, and implementation-specific hooks. Cross-config builds should include generic ARM SMMU, Qualcomm variants, and standalone Qualcomm IOMMU reuse of the register definitions.
