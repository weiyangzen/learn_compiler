# Research: sources/linux/drivers/spi/spi-stm32.c

## Purpose
Implements the main STM32 SPI controller driver for several register families: STM32F4, STM32F7, STM32H7, and STM32MP25. It supports host mode, target mode on capable variants, IRQ/PIO/polling/DMA transfer engines, runtime PM, configurable bits-per-word, 3-wire and ready signaling, and optional SRAM plus MDMA chaining for RX.

## Important APIs/data structures
`struct stm32_spi` is the runtime controller state: device/controller pointers, compatible-specific config, MMIO/clock/IRQ resources, FIFO and feature data, current transfer parameters, DMA/MDMA channels, and optional SRAM buffer. `struct stm32_spi_cfg` is the compatibility dispatch table for register specs, setup functions, transfer engines, IRQ handlers, DMA callbacks, limits, and feature flags. `struct stm32_spi_regspec` abstracts register offsets and masks across STM32FX/H7/MP25 layouts.

## Control flow
Probe selects compatible data, checks optional `spi-slave` support, allocates a host or target controller, maps registers, requests a threaded IRQ, enables the clock and optional reset, discovers FIFO size and MP25 feature set, configures the hardware, registers SPI core callbacks, requests optional DMA and MDMA/SRAM resources, enables runtime PM, and registers the controller. Message preparation programs CPOL, CPHA, LSB-first, target CS-high, ready signaling, and optional deprecated `st,spi-midi-ns`. Each transfer records buffers and lengths, decides DMA eligibility, configures bits-per-word, baud divider, communication type, inter-data idleness, and data count, then runs DMA, polling, or IRQ transfer according to size and variant support. Completion occurs from DMA callbacks or IRQ threads, which disable the controller and call `spi_finalize_current_transfer()`.

## Dependencies
Depends on SPI host/target APIs, OF match data, clocks, reset controllers, DMAEngine, optional generic SRAM pools, pinctrl, runtime PM, threaded IRQs, MMIO polling, and debug/module parameter support. Variant support depends on the function-pointer table rather than preprocessor split files.

## Integration points
Device-tree compatibles are `st,stm32f4-spi`, `st,stm32f7-spi`, `st,stm32h7-spi`, and `st,stm32mp25-spi`. The controller advertises CPOL/CPHA/CS_HIGH/LSB_FIRST/3WIRE/READY, GPIO descriptors, per-variant bits-per-word masks, min/max speeds, optional target abort, and DMA channels to the SPI core. Runtime/system PM hooks gate clocks, switch pinctrl state, suspend/resume the SPI controller, and reconfigure hardware after resume.

## Risks
The broad variant table makes correctness sensitive to matching every register/mask/callback combination; missing callbacks in a variant would fail at runtime. DMA fallback is complex, especially RX DMA plus MDMA chaining through SRAM, and requires careful cleanup on descriptor or submit failures. IRQ and DMA completion paths both disable hardware, so races are controlled by the spinlock but still depend on variant-specific status semantics. Polling mode is chosen from an estimated transfer-time threshold, which can be wrong for unusual clocks or word delays. Target mode is only allowed on capable variants.

## Test/build signals
Build signals include SPI, DMAEngine, OF, reset, genalloc SRAM, pinctrl, runtime PM, and all compatible data compiling cleanly. Runtime validation should cover F4/F7/H7/MP25 compatibles, host and target modes where supported, PIO IRQ, short polling, DMA TX/RX/full-duplex, MDMA chaining with SRAM, 3-wire TX/RX, READY mode, different bits-per-word, message splitting at TSIZE limits, runtime suspend/resume, and transfer abort/error paths such as overrun and mode fault.
