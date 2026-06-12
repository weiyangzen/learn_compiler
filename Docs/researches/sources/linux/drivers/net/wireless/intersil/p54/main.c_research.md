# Research: sources/linux/drivers/net/wireless/intersil/p54/main.c

## Purpose
This file provides the common mac80211 glue for p54 devices. It allocates and registers `ieee80211_hw`, implements mac80211 operations, manages interface/configuration state, beacon templates, filters, keys, power save, statistics, survey data, flushes, and common resource cleanup.

## Important APIs/data structures
Public APIs are `p54_init_common()`, `p54_register_common()`, `p54_free_common()`, `p54_unregister_common()`, and `p54_find_ie()`. The static `ieee80211_ops p54_ops` wires callbacks including TX, start/stop, interface add/remove, `set_tim`, station notifications, key setup, config, flush, BSS changes, multicast/filter configuration, EDCA config, stats, survey, and coverage class. The central state object is `struct p54_common`.

## Control flow
`p54_init_common()` allocates `ieee80211_hw`, initializes queues, locks, completions, work, capabilities, interface modes, TX limits, and default radio state. Bus drivers fill `priv->open`, `priv->stop`, and `priv->tx`, parse firmware/EEPROM, then call `p54_register_common()`.

At runtime, `p54_start()` opens the bus device, initializes EDCA queues, enters monitor mode, sets MAC state, queues statistics work, and resets LEDs. `p54_stop()` stops work, resets state, calls the bus stop hook, purges queues, and clears counters. Interface and BSS callbacks update MAC mode, BSSID, beacon template, basic rates, association state, and TIM handling. Config callbacks coordinate channel changes, power save, idle state, and statistics with `conf_mutex`.

## Dependencies
The file depends on mac80211, p54 firmware I/O helpers from `fwio.c`, TX/RX helpers declared in `p54.h`/`lmac.h`, LED support when enabled, kernel workqueues, completions, SKBs, and module parameters.

## Integration points
PCI, SPI, and USB front ends call the common init/register/free/unregister APIs and provide bus-specific open/stop/TX functions. Firmware I/O helpers are invoked in response to mac80211 callbacks. EEPROM parsing populates bands and survey data consumed by config and survey callbacks.

## Risks
`conf_mutex` serializes many firmware commands; bypassing it can race channel, PS, MAC, and stats changes. Beacon TIM rewriting assumes valid management frame layout and relocates TIM to the tail for firmware mutation. Hardware crypto setup depends on firmware privacy caps and keycache slot accounting. Flush currently waits on firmware accounting and warns on timeout rather than actively recovering.

## Test/build signals
Build signals are successful `p54common` compilation and exported common symbols for bus drivers. Runtime signals include successful `ieee80211_register_hw()`, wiphy name logs, start/stop transitions, interface mode changes, channel scan/setup success, survey data updates, key offload acceptance/fallback, and no TX flush timeout warnings.
