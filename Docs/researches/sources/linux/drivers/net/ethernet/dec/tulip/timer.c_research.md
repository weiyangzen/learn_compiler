# Research: sources/linux/drivers/net/ethernet/dec/tulip/timer.c

## Purpose
`timer.c` provides shared Tulip media-monitoring timers and workqueue logic for several Tulip-family chips. It keeps carrier state, media selection, duplex, and timeout recovery synchronized after initial device bring-up.

## Important APIs/Data Structures
The exported functions are `tulip_media_task()`, `mxic_timer()`, and `comet_timer()`. `tulip_media_task()` is a workqueue callback using `struct tulip_private.media_work`; the other two are `struct timer_list` callbacks.

The important state is `tp->mtable`, `tp->cur_index`, `dev->if_port`, `tp->medialock`, `tp->csr6`, `tp->timeout_recovery`, `tp->timer`, and the media leaf contents parsed from EEPROM. Carrier state is reported through `netif_carrier_on()` and `netif_carrier_off()`.

## Control Flow
`tulip_media_task()` reads CSR12 and, depending on `tp->chip_id`, usually follows the generic media-table path. Without an EEPROM media table it falls back to a long 60-second monitor interval. With a table, type 0 and type 4 leaves are monitored through a specified CSR12 bit. If link beat is missing and media is not locked, the task walks backward through media leaves, skips always-full-duplex entries, calls `tulip_select_media()`, restarts Rx/Tx, and shortens the next tick. MII leaves call `tulip_check_duplex()` and set carrier based on its result. After media handling, timeout recovery is completed under `tp->lock` through `tulip_tx_timeout_complete()`, then the timer is rearmed.

`mxic_timer()` currently logs Macronix negotiation status and rearms for 60 seconds. `comet_timer()` logs Comet MII status and partner capability, checks duplex through the shared MII helper, updates carrier, and rearms every 2 seconds.

## Dependencies
The file depends on `tulip.h`, which supplies timer macros, chip identifiers, media flags, CSR offsets, and helper prototypes. It calls `tulip_select_media()`, `tulip_restart_rxtx()`, `tulip_check_duplex()`, `tulip_mdio_read()`, and `tulip_tx_timeout_complete()`.

## Integration Points
`tulip_core.c` wraps `tulip_media_task()` with a small `tulip_timer()` that schedules work only while the netdevice is running. The chip table selects `tulip_timer` plus `tulip_media_task` for several chips, `mxic_timer` for Macronix variants, and `comet_timer` for ADMtek Comet. `tulip_tx_timeout()` schedules the media work path for some chips by setting `tp->timeout_recovery`.

## Risks
Media-table leaf parsing uses byte offsets and signed bit encodings from EEPROM, so incorrect table data can mis-detect link or switch media incorrectly. Link selection walks backward and wraps, which may repeatedly cycle on systems with no usable media. `tulip_media_task()` runs as workqueue context but still coordinates with timers and interrupts, making `mod_timer()` and lock placement important. Some paths only log and rearm, so chip-specific recovery is limited.

## Test/Build Signals
Build signals are chip-table references in `tulip_core.c` and prototypes in `tulip.h`. Runtime diagnostics include media selection ticks, transceiver monitor ticks, link beat detection or failure, MXIC negotiation status, Comet link status, and carrier changes. Useful tests include non-MII media failover, MII link loss/recovery, transmit timeout recovery, and timer cancellation during device close.
