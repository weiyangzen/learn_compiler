# Research: sources/linux/drivers/ntb/test/ntb_pingpong.c

## Purpose
This file implements a simple NTB ping-pong client that exercises link events, doorbells, scratchpads, and message registers. It periodically rings a selected peer and counts received pongs, making it a basic hardware and driver sanity test.

## Important APIs/data structures
`struct pp_ctx` stores the NTB device, an hrtimer, inbound and outbound doorbell masks, selected peer index, previous/next peer masks, an atomic ping-pong count, a spinlock, and a debugfs directory. Module parameters are `unsafe`, allowing operation on unsafe NTB resources, and `delay_ms`, controlling response delay.

The NTB context callbacks are `pp_link_event()` and `pp_db_event()`. Debugfs exposes `count` as an atomic value.

## Control flow
Probe checks whether doorbells and scratchpads are safe unless `unsafe` is set, validates doorbell masks and at least one scratchpad or message register, allocates context, calculates local inbound doorbell and peer-selection masks, masks events, registers NTB callbacks, enables the link, and creates debugfs.

On link events, `pp_setup()` masks the inbound doorbell, cancels the timer, selects the next available peer from the link bitmask, records the outbound doorbell, and starts the timer. The timer calls `pp_ping()`, which writes the current count to peer scratchpad 0 and message 0, rings the peer doorbell, and unmasks local inbound doorbell events. A doorbell event calls `pp_pong()`, reads local scratchpad/message data, clears message status, increments the count, masks and clears the inbound doorbell, and restarts the timer.

## Dependencies
The file depends on the NTB core link, doorbell, message, and scratchpad APIs; hrtimers; debugfs; atomic counters; spinlocks; and PCI device naming.

## Integration points
It registers as an `ntb_client` and uses `ntb_set_ctx()` to receive events. It is useful with any NTB hardware driver that supports the basic doorbell plus scratchpad or message operations.

## Risks
The test intentionally writes to scratchpad/message register 0 and uses a port-number-derived doorbell bit, so it can conflict with other NTB clients. Message and scratchpad data may differ because message registers require status clearing before rewrite. Peer selection depends on global port ordering and link bitmasks. With `unsafe=1`, it can exercise operations the hardware driver marked unsafe.

## Test/build signals
The module builds under `CONFIG_NTB_PINGPONG`. Runtime success is visible through a debugfs directory under `ntb_pingpong`, an increasing `count` file, and debug logs showing ping and pong data. Basic failure signals include unsupported doorbell configuration, no peer link, or probe rejection due to unsafe resources.
