# Research: sources/linux/include/linux/amd-iommu.h

## Purpose
This header exposes cross-subsystem entry points for AMD IOMMU discovery, interrupt-remapping guest address updates, performance counters, and SEV/SNP-related IOMMU support.

## Important APIs and Data Structures
`struct amd_iommu` is forward declared for performance counter register access. `amd_iommu_detect()` is available when `CONFIG_AMD_IOMMU` is enabled and stubs out otherwise. With both `CONFIG_AMD_IOMMU` and `CONFIG_IRQ_REMAP`, AVIC/guest-address helpers include `amd_iommu_register_ga_log_notifier()`, `amd_iommu_update_ga()`, `amd_iommu_activate_guest_mode()`, and `amd_iommu_deactivate_guest_mode()`. Performance counter APIs include `amd_iommu_get_num_iommus()`, `amd_iommu_pc_supported()`, bank/counter limit helpers, register get/set helpers, and `get_amd_iommu()`. `amd_iommu_snp_disable()` and `amd_iommu_sev_tio_supported()` are gated by `CONFIG_KVM_AMD_SEV`.

## Control Flow
The header defines conditional call surfaces. Disabled feature paths mostly return success or false-like no-op values, allowing callers to compile without the underlying IOMMU feature. Real runtime flow lives in the AMD IOMMU implementation and is reached through these declarations.

## Dependencies
It includes `linux/types.h` and forward declares `task_struct` and `pci_dev` inside the AMD IOMMU config block. The APIs depend on x86 AMD IOMMU support, IRQ remapping, KVM AMD SEV, and the architecture-specific IOMMU implementation.

## Integration Points
Integration points include early IOMMU detection, KVM AVIC interrupt remapping, IOMMU performance monitoring, and SNP/SEV security teardown or capability reporting. Consumers should treat the stubs as feature absence, not proof that hardware work succeeded.

## Risks
Several disabled-config stubs return zero, which can look like success to careless callers. Performance counter access accepts indices, banks, counters, and function numbers; validation must happen in the implementation. Guest-address update functions touch virtualization interrupt delivery and can affect running guests if misused.

## Test and Build Signals
Build signals vary across `CONFIG_AMD_IOMMU`, `CONFIG_IRQ_REMAP`, and `CONFIG_KVM_AMD_SEV`. Runtime signals include IOMMU detection logs, IRQ remapping and AVIC guest behavior, performance counter reads/writes, and SEV/SNP capability paths on supported AMD systems.
