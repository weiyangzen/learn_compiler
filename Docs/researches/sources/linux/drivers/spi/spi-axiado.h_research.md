# Research: sources/linux/drivers/spi/spi-axiado.h

## Purpose
This header defines the register map, bit masks, constants, and private controller state used by the Axiado SPI host driver in `spi-axiado.c`. It is the hardware contract for programming the AX SPI controller.

## Important APIs/Data Structures
The central data structure is `struct ax_spi`, which stores the MMIO base, `ref_clk` and `pclk`, cached clock rate and speed, current TX/RX pointers and byte counters, TX FIFO depth, buffered RX FIFO words for polling and IRQ paths, and discard/copy counters used by transfer completion. Register definitions cover control registers (`AX_SPI_CR1`, `AX_SPI_CR2`, `AX_SPI_CR3`), FIFO count/data registers, clock divider, interrupt mask/status/vector registers, and target-select constants.

## Control Flow
The header itself has no executable flow, but its constants drive the implementation flow in the C file. Initialization clears and enables control registers, transfer setup programs `AX_SPI_SCDR`, FIFO code uses `AX_SPI_TXFIFO`, `AX_SPI_RXFIFO`, and count registers, interrupt code tests `AX_SPI_IVR_MTCV` and `AX_SPI_IVR_RFFV`, and cleanup masks or clears interrupt bits through `AX_SPI_IMR` and `AX_SPI_ISR`.

## Dependencies
The header assumes Linux kernel types such as `void __iomem`, `struct clk`, `u32`, and `u8` are available from the including C file. It has no includes of its own, so it is tightly coupled to the include context of `spi-axiado.c`.

## Integration Points
`AX_SPI_NAME` names the platform driver. `AX_SPI_DEFAULT_NUM_CS`, target-select masks, FIFO constants, and `SPI_AUTOSUSPEND_TIMEOUT` feed controller registration, chip-select handling, and runtime PM timing in the implementation. `AX_SPI_COMMAND_BUFFER_SIZE` limits the command/address staging buffer used by the `spi-mem` path.

## Risks
Many definitions encode hardware behavior directly, so incorrect bit values can silently misprogram the controller. The RX FIFO is represented as 32-bit words with byte extraction state in `struct ax_spi`; any implementation path that fails to reset those fields can mix bytes across transfers. The header uses comments with several typos and no compile-time validation for FIFO depth, chip-select mask width, or command buffer size versus maximum SPI memory protocol overhead.

## Test/Build Signals
Useful build signals are successful inclusion from `spi-axiado.c` and absence of missing type errors. Runtime validation should confirm the register offsets match the hardware manual, FIFO thresholds produce expected interrupts, all four chip-select encodings work, and autosuspend/resume paths preserve enough state for transfers after clock gating.
