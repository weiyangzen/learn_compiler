# Research: sources/linux/drivers/spi/spi-at91-usart.c

## Purpose
`spi-at91-usart.c` turns Microchip AT91 USART controllers into SPI masters. It supports 8-bit SPI transfers with interrupt-driven PIO and optional DMA for larger transfers.

## Important APIs and Data Structures
- `struct at91_usart_spi` stores the parent USART platform device, current transfer, MMIO registers, clock, completion, spinlock, physical base, IRQ, remaining byte counts, cached status, and DMA capability.
- DMA helpers configure TX/RX channels, submit paired slave SG transfers, and use an RX completion callback.
- PIO helpers read status, test TX/RX ready/overrun bits, transmit one byte, and receive one byte.
- SPI callbacks include `setup`, `prepare_message`, `transfer_one`, `unprepare_message`, `cleanup`, and `can_dma`.

## Control Flow
Probe obtains resources from the parent USART platform device, allocates a SPI host, requests optional CS GPIOs, maps the USART registers, requests the parent IRQ, enables the USART clock, initializes SPI mode registers, configures DMA channels, initializes synchronization primitives, and registers the controller.

`setup` computes and caches a USART mode register per SPI device, including CPOL, CPHA, and loopback. `prepare_message` enables RX/TX, enables RX-ready/overrun interrupts, and writes the cached mode. `transfer_one` programs the baud divider, initializes remaining byte counters, then loops until TX and RX counters drain or an overrun occurs. For DMA-capable transfers, it disables RX-ready interrupts, submits RX then TX descriptors, waits up to one second for RX completion, and marks TX done. If DMA setup fails for a transfer, it falls back to PIO. PIO sends bytes when TX ready; RX bytes are consumed in the interrupt handler. `unprepare_message` resets/disables RX/TX and masks interrupts.

## Dependencies
- SPI core, DMAengine, IRQ, completion, spinlock, clock, GPIO descriptor, pinctrl, and PM APIs.
- The SPI platform device is a child of a USART device; resource lookup uses `pdev->dev.parent`.
- Requires DMA channel names `tx` and `rx` for DMA mode, but probe currently treats DMA configuration failure as fatal.

## Integration Points
- Built through `CONFIG_SPI_AT91_USART` as `spi-at91-usart.o`.
- Host advertises `SPI_CPOL`, `SPI_CPHA`, `SPI_LOOP`, `SPI_CS_HIGH`, and 8-bit words only.
- Host flags `SPI_CONTROLLER_MUST_RX` and `SPI_CONTROLLER_MUST_TX` mean SPI core supplies buffers for both directions.
- Runtime/system PM disables and re-enables the USART clock and pinctrl state.

## Risks
- DMA channel configuration failure exits probe instead of registering a PIO-only controller, despite per-transfer fallback logic.
- On DMA timeout, `transfer_one` returns `-EIO` without explicitly terminating submitted DMA in that path.
- PIO loop relies on interrupt handler progress for RX while polling/sending TX in process context.
- `cleanup` declares the cached state as `struct at91_usart_spi_device *`, a type not defined in this file, while setup allocated a `u32`; this is suspicious even though only the pointer value is freed.
- Only 8-bit transfers are supported, matching USART SPI limitations.

## Test and Build Signals
- Build signal: `CONFIG_SPI_AT91_USART` selects `spi-at91-usart.o`.
- Probe requires parent USART MMIO/IRQ, a `usart` clock, optional CS GPIOs, and DMA channels.
- Tests should cover PIO fallback behavior, DMA transfers at and above 16 bytes, overrun interrupt handling, CPOL/CPHA/loopback setup, runtime suspend/resume, and parent-child platform resource wiring.
