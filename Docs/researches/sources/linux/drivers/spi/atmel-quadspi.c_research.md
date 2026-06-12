# Research: sources/linux/drivers/spi/atmel-quadspi.c

## Purpose
This driver implements Atmel/Microchip QSPI and OSPI controllers as `spi-mem` hosts. It supports memory-mapped transfers, controller-specific instruction frame programming, DMA for larger transfers on capable variants, SAMA7G5-specific configuration, pad calibration, clock management, interrupts, and runtime/system power management.

## Important APIs/Data Structures
- `struct atmel_qspi` stores controller resources: register and memory windows, clocks, capabilities, irq state, DMA channels, completions, selected ops, and memory window physical base.
- `struct atmel_qspi_caps` describes SoC features such as SAMA7G5 behavior, register-sync support, gclk, DMA, maximum speed, and clock multiplier handling.
- `struct atmel_qspi_ops` switches between legacy and SAMA7G5 setup/transfer/init paths.
- `struct spi_controller_mem_ops atmel_qspi_mem_ops` exposes `.supports_op`, `.exec_op`, and `.get_name`.
- Mode tables map `spi_mem_op` bus-width combinations to hardware frame widths.

## Control Flow
Probe allocates a SPI host, reads match data capabilities, maps register and memory resources, acquires clocks, optionally initializes DMA, requests an IRQ, enables runtime PM, initializes hardware, and registers the controller. `atmel_qspi_exec_op()` resumes the device, validates the op through configured ops, computes the memory offset, programs instruction/address/frame registers, and transfers data via PIO/memcpy or DMA. Completion waits use status polling first, then IRQ completion. Suspend/resume and remove paths disable controller state and clocks according to variant capabilities.

## Dependencies
The driver depends on platform devices, OF match data, `spi-mem`, clock APIs, DMA engine APIs, completions, `ioremap` resources, IRQ handling, and PM runtime. Kconfig requires `ARCH_AT91 || COMPILE_TEST`, `OF`, and `HAS_IOMEM`.

## Integration Points
The driver registers as `atmel-quadspi` with OF compatibles such as SAMA5D2, SAM9X60, SAM9X7, SAMA7G5, and SAMA7D65 QSPI/OSPI variants. It integrates with the SPI memory layer rather than generic SPI transfers, with MTD/SPI-NOR clients using `exec_op`. DMA integration uses `spi_controller_dma_map_mem_op_data()`.

## Risks
Variant-specific register layouts make capability flags critical. Address and instruction frame generation must match bus width, DDR, octal, dummy-cycle, and address-length constraints. DMA is only useful and correct when the memory window offset and scatterlist mapping are valid. PM paths must preserve clock prepare/enable state across runtime and system sleep. Pad calibration and gclk setup depend on clock rates and may fail on incomplete device-tree clock descriptions.

## Test/Build Signals
Kconfig states the driver only supports `spi-mem`, not generic SPI. Compile coverage should exercise both DMA and non-DMA configurations. Runtime signals include successful probe, IRQ completion for commands, DMA channel acquisition messages when DMA is active, and working SPI-NOR reads/writes across supported bus widths. The source contains a malformed author string lacking a closing `>` in metadata, which is harmless for compilation but visible in module info.
