# Research: sources/linux/drivers/net/wireless/st/cw1200/debug.c

## Purpose
This file implements CW1200 debugfs support. It exposes driver status, firmware counters, and a switch for dumping WSM frames.

## Important APIs/data structures
Public APIs are `cw1200_debug_init` and `cw1200_debug_release`. Debugfs files are `status`, `counters`, and `wsm_dumps`. The code uses `struct cw1200_debug_priv` counters and reads broad state from `struct cw1200_common`, including WSM capabilities, join status, queues, link maps, BH status, PM state, TX locks, and scan state.

## Control flow
`cw1200_debug_init` allocates debug state, creates a `cw1200` debugfs directory under the phy debugfs root, and creates files. Reading `status` formats a large snapshot of current driver state. Reading `counters` queries firmware through `wsm_get_counters_table`. Writing `wsm_dumps` toggles `priv->wsm_enable_wsm_dumps`, which BH code uses for hex dumps.

## Dependencies
It depends on debugfs, seq_file, local `cw1200.h`, `debug.h`, `fwio.h`, WSM counter accessors, and mac80211/wiphy debugfs integration.

## Integration points
`main.c` calls init after `ieee80211_register_hw` and release during unregister. Inline counter helpers in `debug.h` update values that `status` displays. BH TX/RX paths consult the WSM dump flag.

## Risks
The status reader observes many fields without taking every subsystem lock, so output is diagnostic rather than a transactional snapshot. `cw1200_debug_join_status` and link status arrays assume enum values stay in range. Debugfs must be removed before freeing driver state.

## Test/build signals
Build signals include debugfs and seq_file API compatibility. Runtime signals are creation of debugfs files, readable status/counter output, successful WSM counter requests, and WSM hex dumps toggled by writing `1` or another byte.
