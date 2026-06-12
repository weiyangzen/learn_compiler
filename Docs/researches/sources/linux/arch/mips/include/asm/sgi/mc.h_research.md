# Research: sources/linux/arch/mips/include/asm/sgi/mc.h

## Purpose
This header models the SGI memory controller used on IP20/IP22/IP26/IP28-class systems. It exposes registers for CPU control, GIO configuration, memory-bank setup, parity/error reporting, and DMA translation/control.

## Important APIs/Data Structures
The main structure is `struct sgimc_regs`. Important definitions include CPU-control bits `SGIMC_CCTRL0_*` and `SGIMC_CCTRL1_*`, system-ID masks, memory-bank config bits `SGIMC_MCONFIG_*`, error-status bits `SGIMC_CSTAT_*` and `SGIMC_GSTAT_*`, the base address `SGIMC_BASE`, memory-segment bases and sizes, the global `sgimc`, and `sgimc_init()`.

## Control Flow
Platform code uses this register block to configure refresh, parity/error behavior, GIO bus attributes, banked memory layout, and DMA translation. Error-handling paths inspect `cerr/cstat` or `gerr/gstat` depending on whether the failure was seen from CPU or GIO perspective. DMA paths program translation and execution registers in the lower part of the block to move data between GIO and memory.

## Dependencies
The header does not include other headers directly, so it assumes basic integer types are already available through include context. Platform code must map the MMIO block and initialize `sgimc`.

## Integration Points
This file is central to SGI memory sizing, bus setup, error handling, and DMA support. SGI platform initialization and bus/peripheral support depend on the control and status definitions here.

## Risks
The hardware scope is broad, so misuse can affect refresh, parity reporting, endianness, or DMA. The presence of warm-reset bits, PROM-write enable, and bus-mastering configuration means seemingly small mistakes can have system-wide effects.

## Test/Build Signals
Build signals include successful type use by SGI platform code. Runtime signals would include correct memory-bank discovery, reliable parity/error reporting, working DMA paths, and stable GIO bus configuration.
