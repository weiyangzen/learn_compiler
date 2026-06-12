# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu.c

## Purpose

This file is the generic Linux IOMMU driver for ARM SMMUv1 and SMMUv2 implementations. It discovers SMMU capabilities, registers the IOMMU core device, manages stream mapping entries and context banks, allocates io-pgtable-backed domains, handles mapping/unmapping and TLB invalidation, reports faults, and manages runtime/system power state.

## Important APIs/Data Structures

- `struct arm_smmu_device`, `struct arm_smmu_domain`, `struct arm_smmu_cfg`, `struct arm_smmu_smr`, and `struct arm_smmu_s2cr` are defined in `arm-smmu.h` and operated on here.
- `arm_smmu_ops` is the driver-facing `struct iommu_ops`, with identity/blocked domains and default paging domain ops.
- `arm_smmu_init_domain_context()` is the central domain bring-up path: selects translation stage and context format, allocates a context bank, creates io-pgtable ops, programs the context bank, and requests a context fault IRQ.
- Stream management is handled by `arm_smmu_master_alloc_smes()`, `arm_smmu_find_sme()`, `arm_smmu_master_install_s2crs()`, and matching free paths.
- TLB operations are split into stage-1 and stage-2 `struct iommu_flush_ops` implementations.

## Control Flow

Platform probe allocates `arm_smmu_device`, reads DT or ACPI model data, maps registers, lets implementation-specific code wrap or alter the object, collects interrupts and clocks, probes hardware ID registers, requests global fault IRQs, installs firmware RMR bypass stream mappings, resets the SMMU, tests SMR mask behavior, registers the IOMMU device, and enables runtime PM when useful.

Device probing looks up the target SMMU from fwspec or legacy DT bindings, validates stream IDs and masks against hardware limits, allocates per-master configuration, allocates stream mapping entries, writes SMR/S2CR hardware entries, and links the client to the SMMU for runtime PM. Attaching a paging domain initializes the domain context if needed, verifies the domain belongs to the same SMMU, and rewrites the client's stream entries to translation mode with the chosen context bank. Identity and blocked domains directly rewrite stream entries to BYPASS or FAULT. Map/unmap paths call the io-pgtable ops with runtime PM held and synchronize TLBs according to stage/version.

## Dependencies

The driver depends on Linux IOMMU core APIs, io-pgtable formats, OF/ACPI/IORT firmware descriptions, PCI and fsl-mc grouping helpers, DMA reservation helpers from `dma-iommu.h`, clock and runtime PM frameworks, interrupt handling, and implementation hooks declared in `arm-smmu.h`. Qualcomm, NVIDIA, Cavium, and MMU-500-specific behavior is injected via `struct arm_smmu_impl`.

## Integration Points

- `arm_smmu_impl_init()` can substitute implementation callbacks before hardware probing completes.
- IOMMU core calls `arm_smmu_ops` for device probing, grouping, default domain type, domain allocation, mapping, unmapping, and reserved regions.
- `iommu_dma_get_resv_regions()` is used to add generic DMA/MSI reserved regions.
- `arm_smmu_read_context_fault_info()` and `arm_smmu_print_context_fault_info()` are exported to Qualcomm debug handling.
- `arm_smmu_impl_module_init()` and `qcom_smmu_module_init()` are reached via the implementation module init path declared in the header.

## Risks

Stage selection is constrained by both requested domain type and hardware capabilities; forcing a stage through module parameters can disable nested translation. SMR overlap validation must be correct to avoid routing two unrelated stream IDs through incompatible entries. Runtime PM is in map/unmap and fault paths, so missing PM links or failed resume can cause register access failures. Implementation hooks can override register writes, context-bank allocation, TLB sync, S2CR writes, and fault handlers, so generic assumptions must be kept conservative. The RMR bypass preservation path intentionally keeps firmware mappings alive and must run before reset writes invalidate stream state.

## Test/Build Signals

Build signals include clean compilation across DT and ACPI configurations, optional legacy bindings, PCI/fsl-mc support, and implementation modules. Runtime probe logs should report SMMU version, translation stages, stream matching/indexing, context-bank counts, page sizes, and stage address widths. Functional validation should cover device attach to DMA, identity, and blocked domains; map/unmap with TLB sync; global/context fault logging; suspend/resume; and shutdown disabling translation. Regression signals include "stream ID out of range", IRQ count mismatch, TLB sync timeout, and failed context IRQ requests.
