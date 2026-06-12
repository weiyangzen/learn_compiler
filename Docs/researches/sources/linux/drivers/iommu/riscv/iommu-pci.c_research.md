# Research: sources/linux/drivers/iommu/riscv/iommu-pci.c

## Purpose
`iommu-pci.c` is the PCI transport front-end for RISC-V IOMMU hardware. It discovers supported PCI devices, maps the register BAR, allocates MSI/MSI-X interrupt vectors, configures interrupt mode, and delegates shared initialization and teardown to `iommu.c`.

## Important APIs/Data Structures
- PCI IDs include the QEMU/Red Hat RISC-V IOMMU device and a Rivos RISC-V IOMMU GA device.
- `riscv_iommu_pci_probe()` owns PCI enablement, BAR validation, MMIO mapping, `struct riscv_iommu_device` allocation, capability reads, MSI vector allocation, and shared init.
- `riscv_iommu_pci_remove()` calls `riscv_iommu_remove()`.
- `riscv_iommu_pci_shutdown()` calls `riscv_iommu_disable()` for best-effort translation shutdown.
- `riscv_iommu_pci_driver` is registered with `builtin_pci_driver()`.

## Control Flow
Probe enables the PCI function with managed PCI APIs, verifies BAR0 is memory-backed and at least `RISCV_IOMMU_REG_SIZE`, maps BAR0, allocates the shared device structure, sets bus mastering, and stores driver data. It reads `CAPABILITIES` and `FCTL`, then rejects hardware that cannot generate MSI-style interrupts because the PCI front-end does not use wire-signaled interrupts. It allocates between one and four MSI/MSI-X vectors, stores Linux IRQ numbers from MSI descriptors, clears `FCTL.WSI` if set to select message-signaled interrupts, and calls `riscv_iommu_init()`.

Remove unregisters shared IOMMU state through `riscv_iommu_remove()`. Shutdown performs a shorter `riscv_iommu_disable()` path to move hardware toward bare/off behavior without waiting for full cleanup.

## Dependencies
This file depends on Linux PCI managed-resource APIs, MSI support, generic IOMMU headers, and RISC-V IOMMU definitions from `iommu-bits.h` and `iommu.h`. It requires `CONFIG_RISCV_IOMMU_PCI`, which is only enabled when the core driver and `PCI_MSI` are available.

## Integration Points
The file is a front-end only; the shared `struct riscv_iommu_device` is initialized here and then consumed by `riscv_iommu_init()`. Interrupt vector slots map to the queue and event interrupt IDs used by the shared queue code. PCI enumeration binds through the ID table and `builtin_pci_driver`.

## Risks
The PCI path hard-requires MSI/MSI-X; systems exposing only wire-signaled interrupts are rejected. BAR sizing or capability-reporting bugs fail probe early. The vector allocation accepts fewer than `RISCV_IOMMU_INTR_COUNT` vectors, so shared interrupt-vector distribution must correctly multiplex events. Clearing `FCTL.WSI` assumes hardware accepts the write and updates interrupt mode accordingly.

## Test/Build Signals
Build signal is inclusion of `iommu-pci.o` when `CONFIG_RISCV_IOMMU_PCI=y`. Runtime signals include successful `pcim_iomap_regions`, positive `pci_alloc_irq_vectors`, accepted MSI interrupt mode, and successful `riscv_iommu_init()`. QEMU's Red Hat PCI ID is an obvious emulator test target.
