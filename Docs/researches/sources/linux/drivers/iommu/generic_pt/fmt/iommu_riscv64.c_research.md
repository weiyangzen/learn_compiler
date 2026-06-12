# Research: sources/linux/drivers/iommu/generic_pt/fmt/iommu_riscv64.c

## Purpose
This file instantiates the generic IOMMU page-table implementation for RISC-V 64-bit page tables.

## Important APIs/Data Structures
It defines `PT_FMT riscv`, `PT_FMT_VARIANT 64`, and supported features for sign extension, range flushing, and RISC-V Svnapot 64 KiB contiguity. Generated symbols are variant-suffixed through `iommu_template.h`.

## Control Flow
There is no local runtime code. The preprocessor includes `iommu_template.h`, which resolves to `defs_riscv.h`, `riscv.h`, common generic helpers, and production or KUnit implementation headers.

## Dependencies
It depends on `riscv.h` and `defs_riscv.h`, plus the generic page-table framework. The selected feature set requires the RISC-V format to provide sign-extension and Svnapot-aware operations.

## Integration Points
`CONFIG_IOMMU_PT_RISCV64` builds this object for drivers that need RISC-V IOMMU page-table support. The generated hardware info exposes iosatp/FSC fields needed by a RISC-V IOMMU driver.

## Risks
The supported feature set must match the actual hardware mode selected by format initialization. Svnapot support is conditional at runtime, but compiled into this instantiation.

## Test/Build Signals
Build success under `IOMMU_PT_RISCV64` confirms template instantiation. KUnit exercises Sv39, Sv48, Sv57, and Svnapot-enabled/disabled configurations through the format-provided test configs.
