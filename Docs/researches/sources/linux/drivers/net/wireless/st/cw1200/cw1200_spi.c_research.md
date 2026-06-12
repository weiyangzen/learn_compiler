# Research: sources/linux/drivers/net/wireless/st/cw1200/cw1200_spi.c

## Purpose
This file implements the SPI transport frontend for CW1200 devices. It adapts SPI transfers to the common `hwbus_ops` contract, handles GPIO power/reset sequencing, registers threaded IRQ handling, and invokes the shared CW1200 core.

## Important APIs/data structures
`struct hwbus_priv` stores the `spi_device`, core pointer, SPI platform data, a spinlock/waitqueue claiming scheme, GPIO descriptors, and a claimed flag. `cw1200_spi_hwbus_ops` supplies bus read/write, lock/unlock, alignment, and IRQ wake PM callbacks. The SPI driver object binds to `cw1200_wlan_spi`.

## Control flow
Probe clamps SPI speed, configures bits-per-word and mode 0, allocates transport state, acquires reset/powerup GPIOs, powers the device, runs `spi_setup`, subscribes a threaded IRQ, and calls `cw1200_core_probe`. Bus reads/writes build a 16-bit SPI register header from the SDIO-style address and transfer payloads with required byte swapping. Disconnect unsubscribes IRQs, releases the common core, and powers hardware off.

## Dependencies
It depends on Linux SPI, GPIO, interrupt, device, and mac80211 APIs; platform data from `linux/platform_data/net-cw1200.h`; and local core, hwbus, and hwio headers.

## Integration points
The common core uses `hwbus_ops` for all register and frame I/O. The threaded IRQ handler locks the SPI bus and calls `cw1200_irq_handler`. PM suspend calls `cw1200_can_suspend`.

## Risks
`cw1200_spi_memcpy_toio` temporarily byte-swaps the caller's TX buffer and restores it after `spi_sync`; failure or shared-buffer misuse would be hazardous. `plat_data` is assumed present before dereference. The custom bus lock sleeps and must not be used from atomic-only contexts. Reset/power GPIO names and polarity must match board wiring.

## Test/build signals
Build with `CONFIG_CW1200_WLAN_SPI`. Runtime signals are successful SPI probe logs with chip-select/mode/BPW/clock, firmware load, IRQ handling, TX/RX traffic, suspend rejection when busy, and clean disconnect.
