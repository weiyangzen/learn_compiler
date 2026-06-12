# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/main.c

## Purpose

This file is the Libertas thinfirm core driver implementation that binds Marvell thinfirm hardware to mac80211. It initializes the shared adapter, registers `ieee80211_hw`, implements mac80211 callbacks, translates TX/RX frames to firmware descriptors, manages command work and timeout retry, and exports lifecycle hooks for bus-specific modules.

## Important APIs/Data Structures

- `lbtf_add_card()` and `lbtf_remove_card()` create and tear down the mac80211 hardware instance.
- `lbtf_rx()`, `lbtf_send_tx_feedback()`, and `lbtf_bcn_sent()` are exported entry points for transport/event code.
- `lbtf_ops` is the mac80211 operations table: TX, start/stop, interface add/remove, channel config, multicast filtering, BSS changes, and survey reporting.
- `lbtf_cmd_work()` and `command_timer_fn()` coordinate command response processing and command retry after timeout.
- Static channel/rate tables define 2.4 GHz channels 1-14 and Marvell hardware rate IDs.

## Control Flow

- `lbtf_add_card()` allocates `ieee80211_hw`, initializes queues/locks/timer, copies rate/channel tables, programs firmware through the backend, reads hardware specs, validates firmware version, turns the radio off, and registers with mac80211.
- mac80211 `start` enables MAC RX/TX and radio control; `stop` wakes pending command waiters, cancels work, drains buffered broadcast frames, and disables the radio.
- `add_interface` accepts a single station, AP, or mesh interface and sets firmware mode/MAC address. `remove_interface` disables beaconing for AP/mesh and returns to passive mode.
- `tx` stores the skb and queues `tx_work`; `lbtf_tx_work()` builds a `txpd`, fills per-packet rate and destination, sends through `hw_host_to_card()`, and waits for feedback before queues restart.
- `lbtf_rx()` validates radio state, parses `rxpd`, fills `ieee80211_rx_status`, adjusts padding for QoS/A4/A-MSDU layouts, and passes the skb to mac80211.
- Removal unregisters mac80211, stops work/timers, resets hardware if possible, frees command buffers, and frees the hw object.

## Dependencies

- mac80211 APIs for hardware allocation, registration, queue control, channel contexts, beacon generation, RX delivery, and TX status.
- Firmware command helpers declared in `libertas_tf.h` and implemented elsewhere.
- Backend operations supplied through `struct lbtf_ops`.
- Kernel workqueues, timers, spinlocks, mutexes, sk_buff helpers, module parameters, and Ethernet helpers.

## Integration Points

- Transport drivers call `lbtf_add_card()` after discovering hardware and use exported RX/TX feedback/event functions from interrupt or completion paths.
- cfg80211/mac80211 call into `lbtf_ops` for interface lifecycle, channel changes, multicast filter changes, beacon updates, and survey data.
- Command handling integrates with command queue helpers via `lbtf_execute_next_command()`, `lbtf_process_rx_command()`, and `lbtf_complete_command()`.
- Firmware version bounds `LBTF_FW_VER_MIN` and `LBTF_FW_VER_MAX` gate usable thinfirm images.

## Risks

- `priv->vif` is dereferenced in TX work, so TX scheduling assumes a configured interface remains valid until work is cancelled.
- Command timeout handling requeues the current command up to 10 retries; incorrect completion or timer deletion could leave waiters stuck.
- TX uses a single pending `skb_to_tx` and `tx_skb`, matching `hw->queues = 1`; increasing queues would require a broader redesign.
- RX padding fixups use header predicates and `memmove`; mistakes can corrupt frame alignment before mac80211 receives it.
- Firmware version and descriptor constants are hard gates for device compatibility.

## Test/Build Signals

- Build signal: this file requires mac80211 and a Libertas thinfirm transport module that provides `lbtf_ops`.
- Runtime signal: `ieee80211_register_hw()` success, firmware spec update, valid version range, radio start/stop commands, and successful TX feedback indicate the core is functioning.
- RX signal: survey noise, signal strength, rate index adjustment, and absence of CRC failure flags can be checked through wireless tooling and kernel logs.
- Failure signals include command timeout logs, TX host-to-card errors, firmware programming failure, or mac80211 registration failure.
