# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_usb.c

## Purpose
This file provides shared USB helper logic for MT792x-family devices: USB vendor register access, block copy writes, MCU power-on, USB WFDMA/DMASHDL setup, endpoint reset options, WFSYS reset, USB init reset, stop, and disconnect cleanup.

## Important APIs/Data Structures
Exports include `mt792xu_rr()`, `mt792xu_wr()`, `mt792xu_rmw()`, `mt792xu_copy()`, `mt792xu_mcu_power_on()`, `mt792xu_dma_init()`, `mt792xu_wfsys_reset()`, `mt792xu_init_reset()`, `mt792xu_stop()`, and `mt792xu_disconnect()`. It defines `mt792xu_wfsys_desc` entries for MT7921-like and MT7925 reset/done register behavior.

## Control Flow
Register access serializes USB vendor requests with `usb_ctrl_mtx`. DMA init programs UWFDMA prefetch windows, enables TX/RX DMA, configures DMASHDL refill/quota/queue maps/schedule sets, sets the reinit marker, enables UDMA RX/TX, optionally switches RX event delivery to endpoint 4, and clears endpoint reset options. WFSYS reset toggles chip-specific reset registers through UHW vendor requests, waits for chip-specific init-done values, and returns timeout on failure. Disconnect unregisters the mt76 device, resets WFSYS, purges MCU responses, deinitializes queues, drops the USB device reference, and frees the mt76 device.

## Dependencies
It depends on Linux USB APIs, mt76 USB vendor request helpers, MT792x registers, mt76 queue cleanup, and mac80211 stop hooks.

## Integration Points
MT7925 USB probe installs these functions as bus ops and HIF helpers. Other MT792x USB variants can share the same register and reset machinery.

## Risks
USB control operations must remain serialized. WFSYS reset differs by chip, so wrong descriptor selection causes timeout or incomplete reset. DMA and endpoint reset configuration must match firmware/USB endpoint layout.

## Test/Build Signals
Runtime signals include successful USB register reads/writes, MCU power-on polling, DMA init without timeout, reset recovery, clean disconnect, and no queue/resource leaks after unplug.
