# Research: sources/linux/drivers/net/wireless/silabs/wfx/bus.h

## Purpose
`bus.h` defines the common hardware bus abstraction for WFX SDIO and SPI transports.

## Important APIs/Data Structures
Register IDs `WFX_REG_CONFIG` through `WFX_REG_FRAME_OUT` name the chip register windows. `struct wfx_hwbus_ops` provides bus callbacks for `copy_from_io`, `copy_to_io`, IRQ subscribe/unsubscribe, locking, size alignment, and wakeup enablement. It also declares `wfx_sdio_driver` and `wfx_spi_driver`.

## Control Flow
Core code calls the ops through `wfx_dev->hwbus_ops`. The low-level `hwio` layer serializes bus access through `lock`/`unlock`, while bus drivers provide address translation, interrupt setup, and DMA alignment behavior.

## Dependencies
It includes SDIO and SPI kernel headers because it exposes both driver declarations.

## Integration Points
This is the boundary between transport-neutral WFX core code and transport-specific SDIO/SPI implementations.

## Risks
The ops must honor alignment, endianness, locking, and register numbering expected by `hwio` and `bh`. A transport that misreports `align_size()` can corrupt DMA transfers or HIF message framing.

## Test/Build Signals
Signals include both SPI and SDIO builds, successful register read/write traces, correct IRQ subscription, and data path operation over each bus backend.
