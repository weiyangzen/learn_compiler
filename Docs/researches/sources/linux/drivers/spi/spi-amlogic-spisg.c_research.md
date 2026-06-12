# Research: sources/linux/drivers/spi/spi-amlogic-spisg.c

## Purpose
This driver implements the Amlogic SPISG scatter-gather SPI controller for generic SPI host or target operation. It builds hardware descriptors for SPI transfers, supports PIO, memory, and SG data modes, and drives completion through an IRQ/status register.

## Important APIs/Data Structures
- `struct spisg_device` stores controller, platform device, regmap, clocks, divider table, completion, target flag, and effective speed.
- `struct spisg_descriptor` and `struct spisg_descriptor_extra` encode transfer descriptors and mapped buffer metadata.
- `struct spisg_sg_link` describes SG link entries consumed by hardware.
- Controller hooks include `transfer_one_message`, `prepare_message`, `setup`, `cleanup`, `target_abort`, and `can_dma`.

## Control Flow
Probe selects host or target allocation based on device properties, initializes regmap, IRQ, reset, clocks, runtime PM, controller mode bits, DMA limits, and registers the SPI controller. For each SPI message, `prepare_message()` sets mode and clock fields, `transfer_one_message()` allocates descriptors, maps buffers or scatterlists, appends optional null descriptors for CS hold delays, maps the descriptor chain, starts hardware, waits for IRQ completion or timeout, unmaps resources, and finalizes the message.

## Dependencies
The driver depends on platform/OF probing, regmap MMIO, clock provider/divider APIs, reset control, DMA mapping, runtime PM, IRQs, completions, and the SPI core. Kconfig depends on `COMMON_CLK` and `ARCH_MESON || COMPILE_TEST`.

## Integration Points
The OF match table binds Amlogic SPISG hardware. Unlike SPIFC drivers, this integrates with generic SPI messages and can allocate either a host or target controller. SPI core DMA mapping state feeds the driver's SG descriptor generation.

## Risks
Descriptor construction is sensitive to transfer direction, mapped versus unmapped buffers, DMA segment sizes, and data-lane selection. Target mode has different ready/interrupt behavior and uses `target_abort`. Clock divider registration and runtime PM need correct enable/disable ordering. The maximum block size and descriptor length fields constrain very large transfers.

## Test/Build Signals
Build coverage should include common clock, reset, DMA mapping, and SPI target-capable configurations. Runtime tests should cover host transfers with TX-only, RX-only, full-duplex, SG DMA, PIO-sized transfers, target abort, mode changes, CS setup/hold delays, and runtime suspend/resume. IRQ status bits for descriptor errors are the primary hardware failure signals.
