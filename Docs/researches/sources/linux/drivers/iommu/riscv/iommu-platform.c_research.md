# Research: sources/linux/drivers/iommu/riscv/iommu-platform.c

## Purpose
`iommu-platform.c` is the platform-device front-end for RISC-V IOMMU hardware described by Device Tree or ACPI. It maps MMIO registers, chooses MSI or wire-signaled interrupt delivery, programs the hardware MSI configuration table when needed, and delegates shared driver initialization to `iommu.c`.

## Important APIs/Data Structures
- `riscv_iommu_write_msi_msg()` is the platform MSI write callback that stores MSI address/data into the RISC-V IOMMU MSI configuration table.
- `riscv_iommu_platform_probe()` allocates and initializes `struct riscv_iommu_device`, maps registers, reads capabilities/control state, configures interrupts, and calls `riscv_iommu_init()`.
- `riscv_iommu_platform_remove()` calls shared removal and frees platform MSIs when MSI mode was used.
- `riscv_iommu_platform_shutdown()` calls `riscv_iommu_disable()`.
- OF compatible string is `"riscv,iommu"`; ACPI match ID is `"RSCV0004"`.

## Control Flow
Probe allocates a shared IOMMU object and maps resource 0. It reads `CAPABILITIES` and `FCTL`, then inspects the interrupt generation setting. If MSI is supported, it configures an MSI domain from OF or ACPI IMSIC data, allocates one MSI per architectural interrupt slot, records Linux IRQ numbers, clears `FCTL.WSI`, and logs MSI use. If MSI setup fails and hardware also supports wire-signaled interrupts, it falls back to platform IRQ resources. In WSI mode it counts platform IRQs, caps them at `RISCV_IOMMU_INTR_COUNT`, stores each IRQ, sets `FCTL.WSI`, and logs WSI use. Invalid or unsupported interrupt generation modes fail probe. Successful interrupt setup flows into `riscv_iommu_init()`.

Remove checks the selected interrupt mode from `FCTL`, runs `riscv_iommu_remove()`, and frees platform MSI allocations if applicable. Shutdown bypasses full unregister and disables translation/queues.

## Dependencies
The file depends on platform-device resource APIs, OF IRQ/MSI support, ACPI IMSIC helpers, platform MSI allocation, generic MSI descriptors, and the shared RISC-V IOMMU headers. MSI mode requires a usable MSI domain; WSI mode requires platform IRQ resources.

## Integration Points
The platform front-end creates the same `struct riscv_iommu_device` consumed by `iommu.c`. Its `irqs[]`, `irqs_count`, `caps`, and `fctl` fields feed queue setup and interrupt-vector distribution in shared initialization. Firmware integration is through OF compatible matching or ACPI ID matching, with RIMT registration handled later in shared code.

## Risks
MSI address masking in `riscv_iommu_write_msi_msg()` can silently redirect to an address representable by the hardware table after logging once. ACPI MSI-domain lookup depends on IMSIC fwnode availability. Fallback from MSI to WSI only works when hardware reports `IGS_BOTH`. Platform IRQ count may be less than four, forcing vector multiplexing.

## Test/Build Signals
Build signal is `iommu-platform.o` included with core RISC-V IOMMU support. Runtime probe should log either `"using MSIs"` or `"using wire-signaled interrupts"`, then succeed in `riscv_iommu_init()`. Tests should cover OF MSI, ACPI MSI, WSI fallback, invalid IGS rejection, MSI table programming, remove-time MSI free, and shutdown disable behavior.
