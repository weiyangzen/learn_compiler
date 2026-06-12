# Research: sources/linux/drivers/gpio/gpio-pcf857x.c

## Purpose
This I2C driver supports PCF857x/PCA857x/PCA967x/MAX7328/MAX7329 quasi-bidirectional GPIO expanders with 8 or 16 lines and optional change-detection interrupt support.

## Important APIs/Data Structures
`struct pcf857x` stores the gpiochip, I2C client, lock, software output latch, last status, enabled IRQ mask, and width-specific read/write function pointers. The driver supplies 8-bit SMBus helpers and 16-bit little-endian I2C helpers.

## Control Flow
Probe allocates state, optionally toggles a reset GPIO, reads optional `lines-initial-states`, selects 8- or 16-bit transfer helpers, verifies the chip is present, initializes the software latch/status, configures optional threaded IRQ support, and registers the gpiochip. Direction input writes a one bit to release the line. Output writes the latch bit low or high. The IRQ thread reads current state, compares it to cached status masked by enabled IRQs, and handles changed lines.

## Dependencies
The driver depends on I2C functionality appropriate to device width, optional reset GPIO, OF/I2C match data, GPIO core, and nested IRQ handling.

## Integration Points
It registers after I2C postcore initialization via `subsys_initcall()` so board code can use these expanders early. It supports optional `lines-initial-states` to reduce startup glitches caused by unknown latch state.

## Risks
Quasi-bidirectional hardware means software cannot truly distinguish input-low from output-low without latch history. IRQ handling detects changes only, not configured edge polarity, and depends on the cached status. Shutdown drives all lines high, which is safe for the expander reset model but can affect attached hardware.

## Test/Build Signals
Build requires I2C, GPIO, and IRQ support. Runtime tests should cover 8- and 16-bit transfer paths, reset behavior, initial latch settings, input release semantics, bulk get/set, and IRQ change detection on enabled lines.
