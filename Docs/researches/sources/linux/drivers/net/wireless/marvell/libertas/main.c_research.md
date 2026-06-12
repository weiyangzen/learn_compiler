# Research: sources/linux/drivers/net/wireless/marvell/libertas/main.c

## Purpose
`main.c` is the full Libertas core library. It allocates the common device state, runs the main service thread, manages interface start/stop, multicast filtering, command/event scheduling, firmware setup, suspend/resume, and registration with cfg80211/netdev/debugfs/mesh.

## Important APIs/data structures
Exported entry points include `lbs_add_card`, `lbs_remove_card`, `lbs_start_card`, `lbs_stop_card`, `lbs_suspend`, `lbs_resume`, `lbs_host_to_card_done`, `lbs_queue_event`, and `lbs_notify_command_response`. Core state lives in `struct lbs_private` from `dev.h`, with command queues, event FIFO, response buffers, timers, power-save fields, and bus callbacks populated by transport drivers.

## Control flow
Transport probes call `lbs_add_card` to allocate cfg80211 state, netdev, command buffers, event FIFO, main thread, and worker queue. After firmware is ready, transports call `lbs_start_card`, which runs `lbs_setup_firmware`, initializes mesh when supported, registers cfg80211/netdev, and initializes debugfs. `lbs_thread` sleeps on `priv->waitq` until a command response, event, timeout, pending command, or TX packet needs processing. It serializes command execution, event handling, power-save sleep confirmation, and pending TX delivery through `hw_host_to_card`.

## Dependencies
The core depends on Linux netdevice, kthread, kfifo, timers, cfg80211, debugfs, and Libertas command/config/mesh helpers. Transport drivers provide `hw_host_to_card` and optional power/reset callbacks.

## Integration points
SDIO, SPI, and USB transports enter through exported card lifecycle and notification functions. TX enters through `ndo_start_xmit = lbs_hard_start_xmit`; RX is called by transports. Mesh hooks are initialized from `lbs_start_card` and removed by `lbs_stop_card`/`lbs_remove_card`.

## Risks
The thread's state machine depends on `dnld_sent`, `cur_cmd`, response buffer indices, and `fw_ready` being updated under the driver lock. Incorrect wakeups can deadlock command processing. Removal must stop workers after firmware load waits and before freeing queues. Suspend/resume must preserve deep sleep and host sleep state without leaving netdev queues active.

## Test/build signals
Useful signals are successful module init/debugfs init, card add/start/stop/remove across all transports, no command timeout or TX lockup timer firing under normal traffic, correct multicast/promiscuous updates, and clean cfg80211/netdev registration.
