# Research: sources/linux/drivers/iommu/riscv/iommu.h

## Purpose
`iommu.h` defines the shared private interface between the RISC-V IOMMU transport front-ends and the common implementation. It provides the device and queue structures, shared lifecycle prototypes, and MMIO access helpers.

## Important APIs/Data Structures
- `struct riscv_iommu_queue` represents a hardware queue, including atomic producer/head/tail indices, queue length mask, interrupt number, owning IOMMU, base pointer, DMA/physical address, register offsets, and architectural queue ID.
- `struct riscv_iommu_device` represents one RISC-V IOMMU instance with `struct iommu_device`, backing `struct device`, mapped register space, capabilities, feature-control state, interrupt vectors, command/fault queues, and device-directory root data.
- Shared lifecycle functions are `riscv_iommu_init()`, `riscv_iommu_remove()`, and `riscv_iommu_disable()`.
- MMIO helpers include relaxed 32-bit and 64-bit reads/writes plus timeout polling wrappers for 32-bit and 64-bit registers.

## Control Flow
Front-ends fill `riscv_iommu_device.dev`, `.reg`, `.caps`, `.fctl`, `.irqs[]`, and `.irqs_count` before calling `riscv_iommu_init()`. The shared implementation then initializes queue fields, device directory state, hardware mode, sysfs, and generic IOMMU registration. Remove and shutdown paths call the exported cleanup/disable functions through this header.

The MMIO macros define how all RISC-V IOMMU register access is performed. Queue setup, DDTP programming, interrupt pending checks, feature-control writes, and timeout polling all use these wrappers.

## Dependencies
The header includes generic IOMMU types, base Linux types, polling helpers, and `iommu-bits.h` for architecture constants. It assumes front-ends provide a valid `void __iomem *reg` mapping before any MMIO macro is used.

## Integration Points
`iommu-pci.c` and `iommu-platform.c` include this header to allocate and initialize shared devices. `iommu.c` includes it for structure definitions and MMIO access. The `struct iommu_device` member integrates with the Linux IOMMU core, while `struct device *dev` ties devres, logging, DMA allocation, and IRQ registration back to the transport device.

## Risks
All register access is relaxed, so the common implementation must add explicit ordering where hardware-visible memory updates require it. The queue fields use unbounded atomic indices and a mask; misuse can corrupt ring accounting. Transport front-ends must correctly populate `caps`, `fctl`, and interrupt data before shared init, or capability checks and queue setup can behave incorrectly.

## Test/Build Signals
Compile-time signals are successful builds of all three RISC-V implementation files. Runtime signals include readable registers through the MMIO macros, timeout helpers correctly detecting busy-bit completion, and shared init succeeding for both PCI and platform devices with the same structure contract.
