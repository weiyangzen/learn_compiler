# Research: sources/linux/drivers/net/wireless/ti/wl1251/spi.c

## Purpose
`spi.c` is the wl1251 SPI bus backend. It implements WSPI reset/wakeup, bus read/write transactions, GPIO/regulator power handling, IRQ scheduling, and SPI driver probe/remove.

## Important APIs/Data Structures
The local bus-private structure is `struct wl1251_spi`, containing `struct spi_device *spi` and optional power GPIO. `wl1251_spi_ops` implements `read`, `write`, `reset`, `enable_irq`, `disable_irq`, and `power`. WSPI command bit definitions come from `spi.h`.

## Control Flow
Probe requires a device tree node, allocates private state and wl1251 hardware, assigns `if_ops`, sets `bits_per_word` to 32, configures SPI, reads EEPROM property, requests optional power GPIO, validates IRQ, requests IRQ, enables the VIO regulator, and calls `wl1251_init_ieee80211()`. Reset sends all-ones bytes; wake sends the WSPI init command with CRC7 and byte-swapping. Reads send a command, consume busy words, then receive payload; writes send command plus payload.

## Dependencies
It depends on Linux SPI, IRQ, GPIO descriptor, regulator, OF, CRC7, and byte-swap helpers, plus wl1251 core APIs and register constants.

## Integration Points
The wl1251 core calls the SPI callbacks through `wl->if_ops`. IRQs queue `wl->irq_work`. Power sequencing combines regulator enable from probe with optional GPIO toggles through the generic power callback.

## Risks
SPI read path has a FIXME for busy-word validation, so protocol errors may go undetected. Reset/wake allocation failures only log and return void. Probe frees hardware with `ieee80211_free_hw()` on some errors instead of the full wl1251 cleanup path because registration has not completed.

## Test/Build Signals
Build validates SPI driver registration. Runtime signs are successful `spi_setup`, VIO regulator enable, IRQ delivery, WSPI init dumps when debug is enabled, firmware boot, and absence of SPI transfer failures or invalid chip IDs.
