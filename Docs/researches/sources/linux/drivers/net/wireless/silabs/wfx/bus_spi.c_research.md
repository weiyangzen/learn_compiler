# Research: sources/linux/drivers/net/wireless/silabs/wfx/bus_spi.c

## Purpose
`bus_spi.c` implements the WFX SPI backend, including SPI transfer framing, optional reset GPIO handling, IRQ subscription, wakeup support, probe, and removal.

## Important APIs/Data Structures
`struct wfx_spi_priv` stores the SPI device, core `wfx_dev`, optional reset GPIO, and `need_swab` byte-order flag. `wfx_spi_hwbus_ops` implements the bus abstraction. SPI and OF match tables cover WF200 and board variants.

## Control Flow
Probe sets a default 16-bit word size, validates driver data, optionally toggles reset GPIO, determines whether byte swapping is required, initializes common WFX core, and calls `wfx_probe()`. IO callbacks build a 16-bit register/count command, perform two-transfer SPI messages, and handle CONFIG register byte order specially.

## Dependencies
It depends on SPI core APIs, GPIO descriptors, IRQ helpers, PM wake IRQ support, `wfx_init_common()`, `wfx_probe()`, and BH RX requests.

## Integration Points
This backend registers from `main.c` module init and supplies transport services used by `hwio`, `fwio`, `bh`, and all HIF paths.

## Risks
Byte order is subtle: 8-bit SPI or big-endian hosts require `swab16`, and CONFIG payloads are special. SPI speeds above 50 MHz are warned. Missing reset GPIO may leave firmware boot unreliable.

## Test/Build Signals
Signals include SPI probe with 8-bit and 16-bit controllers, successful firmware upload, IRQ-triggered RX, suspend/resume wake IRQ handling, and no corrupted CONFIG register traces.
