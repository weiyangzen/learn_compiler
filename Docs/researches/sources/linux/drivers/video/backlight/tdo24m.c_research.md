# Research: sources/linux/drivers/video/backlight/tdo24m.c

## Purpose
This file implements an SPI LCD panel driver for Toppoly TDO24M and TDO35S panels. It exposes the panel through the Linux LCD class and sends command sequences over SPI for reset, power, and VGA/QVGA mode selection.

## Important APIs and Data Structures
`struct tdo24m` stores the SPI device, LCD device, reusable SPI message/transfer, transmit buffer, model-specific mode-adjust callback, color inversion flag, current power, and current mode.

Command macros `CMD0`, `CMD1`, `CMD2`, and `CMD_NULL` encode command parameter count into 32-bit table entries. Static command arrays define panel reset, power on/off, panel configuration, and mode-specific transfer/pass-through sequences. `tdo24m_ops` provides `.get_power`, `.set_power`, and `.set_mode`.

## Control Flow
Probe selects the model from `tdo24m_platform_data`, configures the SPI device for 8-bit mode 3, allocates state and transfer buffer, initializes the reusable SPI message, chooses model-specific callbacks, registers the LCD device, stores driver data, and powers the panel on.

`tdo24m_writes()` walks a command table, optionally skips inversion commands, packs command bytes based on parameter count, and calls `spi_sync()`. Power transitions send power-on/off tables and mode configuration as needed. `set_mode` chooses VGA when either dimension is 640 or 480, otherwise QVGA. Suspend, remove, and shutdown all power the panel off; resume powers it on.

## Dependencies
The driver depends on SPI, LCD class, devm allocation, and platform data from `<linux/spi/tdo24m.h>`. It binds as SPI driver `tdo24m`.

## Integration Points
The panel integrates with display code through the LCD class. Board data selects TDO24M versus TDO35S; display mode changes call the LCD `.set_mode` hook with resolution.

## Risks
Command sequencing and delays are entirely table-driven and hardware-sensitive. `tdo24m_adj_mode()` and `tdo35s_adj_mode()` ignore errors from intermediate `tdo24m_writes()` calls except by returning success after the sequence; failures can be lost. The snapshot includes a duplicated `case MODE_VGA:` in `tdo35s_adj_mode()`, which is harmless only if the compiler accepts it as duplicate case would normally fail. The mode heuristic treats either 640 or 480 as VGA, which can misclassify unusual dimensions.

## Test and Build Signals
Build with SPI and LCD support plus the TDO24M platform-data header. Runtime tests should check SPI setup, probe power-on, power-off on remove/shutdown/suspend, resume reconfiguration, VGA and QVGA mode switching, color inversion behavior for each model, and compiler diagnostics around duplicated switch labels.
