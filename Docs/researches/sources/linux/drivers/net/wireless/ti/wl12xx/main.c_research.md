# Research: sources/linux/drivers/net/wireless/ti/wl12xx/main.c

## Purpose
`main.c` is the wl12xx chip-specific layer for wlcore. It supplies default configuration, partition/register tables, chip identification, boot sequencing, clock setup, firmware/NVS selection, TX/RX descriptor adaptation, event/debugfs hooks, hardware init, platform probe/remove, and wlcore operation callbacks.

## Important APIs/Data Structures
Core objects are `wl12xx_conf`, `wl12xx_default_priv_conf`, `wl12xx_ptable`, `wl12xx_rtable`, `wl12xx_ops`, rate-index tables, HT capabilities, interface combinations, and clock tables. Important routines include `wl12xx_identify_chip()`, `wl12xx_boot()`, `wl12xx_hw_init()`, `wl12xx_setup()`, `wl12xx_probe()`, and many static wlcore op callbacks.

## Control Flow
Probe allocates wlcore hardware with wl12xx private/event sizes, assigns ops and partitions, then calls `wlcore_probe()`. Setup fills wlcore capabilities, tables, config, clocks, and private RX address buffer. Boot programs clocks, uploads NVS/firmware through wlcore, sets event masks, runs firmware, and enables interrupts. Hardware init sends chip-specific general/radio parameters and host interface config. Remove frees private RX memory and delegates to wlcore.

## Dependencies
It depends extensively on wlcore headers (`wlcore.h`, `io.h`, `acx.h`, `tx.h`, `rx.h`, `boot.h`) plus local `reg.h`, `cmd.h`, `acx.h`, `scan.h`, `event.h`, `debugfs.h`, and `conf.h`.

## Integration Points
This file is the glue between platform devices and wlcore. wlcore calls `wl12xx_ops` for chip-specific operations, while local command/event/debugfs files implement selected callbacks.

## Risks
Clock and top-register programming is hardware-sensitive and timeout-prone. Chip identification sets quirks and firmware names; a wrong ID path breaks boot. Some callbacks unlock the mutex during IRQ disable in PLT init. Module parameters can override platform clocks with invalid strings that only log errors.

## Test/Build Signals
Build validates wlcore ops compatibility. Runtime signs include valid chip ID/PG version, selected firmware name, successful NVS/firmware upload, interrupt enablement, readable stats, TX/RX traffic, scan operation, and clean platform remove.
