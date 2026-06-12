# Research: sources/linux/drivers/spi/spi-airoha-snfi.c

## Purpose
This driver exposes the Airoha SPI NAND Flash Interface as a `spi-mem` controller. It drives SPI-NAND command FIFO operations and optimized page read/write paths through the NFI engine, including optional DMA-like direct mapping operations.

## Important APIs/Data Structures
- `struct airoha_snand_ctrl` stores SPI controller state, regmaps for SPI control and NFI register blocks, mapped resources, and IRQ/completion data.
- Register definitions are split between SPI control registers and NFI registers for NAND-style page/cache operations.
- `enum airoha_snand_mode` and chip-select definitions model controller operating modes.
- `airoha_snand_mem_ops` and `airoha_snand_nodma_mem_ops` implement `spi_controller_mem_ops` with support checks, dirmap hooks, and `exec_op`.

## Control Flow
Probe maps resources, initializes regmaps, configures the controller, selects the appropriate mem-ops set, and registers the SPI controller. Generic `exec_op` emits command/address/data sequences through FIFO helpers. Page-oriented SPI-NAND operations are detected by opcode and routed through dirmap read/write paths that program NFI registers, trigger read/write, wait for completion/interrupt state, and move data through the controller buffer.

## Dependencies
The driver depends on platform/OF probing, `spi-mem`, `regmap_mmio`, I/O polling, interrupt/completion primitives, and SPI-NAND opcode semantics. Kconfig depends on `ARCH_AIROHA || COMPILE_TEST`, `SPI_MASTER`, and selects `REGMAP_MMIO`.

## Integration Points
It integrates with SPI-NAND and MTD through the `spi-mem` direct mapping API. The Kconfig help states it is implemented as a SPI-MEM controller; clients should use memory operations rather than generic SPI message transfer. The OF match table binds the controller to Airoha SoC device-tree nodes.

## Risks
The driver has many opcode-specific fast paths; unsupported or slightly different NAND command layouts can fall back or fail. FIFO length limits and `SPI_MAX_TRANSFER_SIZE` constrain generic transfers. Page operation detection must match SPI-NAND core expectations for cache reads, program loads, erase, features, and ID/reset commands. IRQ and polling timeout handling are important because stuck NFI state can block memory operations.

## Test/Build Signals
Build requires the selected regmap and SPI memory symbols. Runtime validation should include SPI-NAND probe, ID read, feature get/set, page read/write through dirmap, and fallback command execution for small non-page commands. Timeout or FIFO full/empty errors are the main negative signals to inspect in logs.
