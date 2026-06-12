# Research: sources/linux/drivers/video/backlight/ili922x.c

## Purpose
`ili922x.c` drives Ilitek ILI9221/ILI9222-style SPI LCD controllers through the LCD class. It initializes controller registers, controls sleep/display state, and supports optional byte inversion for board wiring quirks.

## Important APIs/Data Structures
`struct ili922x` stores the SPI device, LCD device, power state, and register I/O buffer. Register macros cover power, gamma, GRAM, window, and oscillator settings. Module parameters `ili922x_id` and `tx_invert` influence SPI start-byte format and byte inversion.

## Control Flow
Probe configures SPI, reads and validates the controller ID, registers the LCD device, and powers the panel on. Register I/O builds start bytes for index/data and read/write cycles. `ili922x_display_init()` programs oscillator, power, gamma, scan, and GRAM-window registers. LCD power calls transition between `ili922x_poweron()` and `ili922x_poweroff()`.

## Dependencies
It depends on SPI, the LCD class, delay helpers, module parameters, and Ilitek register protocol definitions local to the file.

## Integration Points
It binds as an SPI driver named `ili922x`. The LCD class exposes power state; display memory access is prepared with `set_write_to_gram_reg()` for higher-level display writers.

## Risks
The SPI command protocol is custom and sensitive to controller ID and wiring. Debug register dumps read many registers when enabled. Initialization constants are fixed and may not fit all panels using the same controller family.

## Test/Build Signals
Build requires SPI and LCD support. Runtime signals include a valid masked device ID, successful LCD registration, and no transfer failures in initialization or power transitions.
