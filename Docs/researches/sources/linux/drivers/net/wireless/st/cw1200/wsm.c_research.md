# Research: sources/linux/drivers/net/wireless/st/cw1200/wsm.c

## Purpose
This file implements the CW1200 WSM host interface. It serializes host commands into firmware buffers, parses firmware confirmations and indications, arbitrates command-vs-data TX for the BH thread, handles firmware exceptions, and provides TX lock/flush semantics for state transitions.

## Important APIs/Data Structures
- `WSM_GET*`, `WSM_PUT*`, and `WSM_SKIP` are bounds-checked buffer cursor macros used for little-endian firmware payloads.
- Command wrappers include `wsm_configuration()`, `wsm_reset()`, `wsm_read_mib()`, `wsm_write_mib()`, `wsm_scan()`, `wsm_join()`, `wsm_set_pm()`, `wsm_start()`, key, queue, EDCA, channel, beacon, IE, and link-map commands.
- Confirmation parsers include `wsm_generic_confirm()`, `wsm_configuration_confirm()`, `wsm_read_mib_confirm()`, `wsm_join_confirm()`, `wsm_tx_confirm()`, and `wsm_multi_tx_confirm()`.
- Indication handlers include startup, receive, event, channel switch, PM complete, scan complete, join complete, BA timeout, and suspend/resume.
- `wsm_cmd_send()` serializes commands through `priv->wsm_cmd`, wakes BH, and waits on `wsm_cmd_wq`.
- `wsm_get_tx()` chooses either a pending command or a queued data frame for the BH transport.
- `struct wsm_buf` is dynamically grown command-buffer storage initialized by `wsm_buf_init()`.

## Control Flow
Host command helpers lock `wsm_cmd_mux`, append payload fields with `WSM_PUT*`, and call `wsm_cmd_send()`. `wsm_cmd_send()` waits for the previous command slot to finish, writes the WSM header and command id, publishes `priv->wsm_cmd.ptr/len/arg/cmd`, wakes the BH thread, then waits for a matching confirmation or times out and terminates BH on stuck firmware.

Incoming WSM frames enter `wsm_handle_rx()`. TX confirmations are dispatched directly to `wsm_tx_confirm()` or `wsm_multi_tx_confirm()`. Command confirmations are matched against the outstanding command id, parsed by command-specific confirm handlers or `wsm_generic_confirm()`, stored in `priv->wsm_cmd.ret`, and wake command waiters. Indications are routed by WSM id to startup, RX, event queueing, scan/join callbacks, channel/PM waits, and suspend/resume callbacks.

Data TX arbitration happens in `wsm_get_tx()`. Command traffic has priority. Otherwise the function honors `tx_lock`, AP power-save masks, multicast-after-DTIM state, UAPSD/PS-Poll allowances, EDCA priority scoring, and optional TX bursting. `wsm_handle_tx_data()` may consume frames locally by dropping invalid-state frames, converting probe requests into scan work, triggering default-WEP-key work, or scheduling unjoin on deauth.

TX locking uses `wsm_lock_tx()`, `wsm_lock_tx_async()`, `wsm_flush_tx()`, and `wsm_unlock_tx()`. Flush waits for firmware-owned frames to drain or marks `bh_error` and wakes BH if they remain stuck past the last-chance timeout.

## Dependencies
The file depends on CW1200 core state, queue helpers, BH wakeups, station/event callbacks, Linux wait queues, skbs, random scoring, and mac80211 frame helpers. It calls many higher-level CW1200 callbacks declared outside the file, including scan/join complete, RX/TX callbacks, suspend/resume, unjoin work, and power-save updates.

## Integration Points
- Command wrappers are the firmware-control API consumed by station setup, scan, key, power-save, filtering, and TX policy code.
- The BH transport calls `wsm_get_tx()` to fetch command/data frames and `wsm_txed()` after transmission.
- `wsm_handle_rx()` is the central RX demux called by the transport for every firmware message.
- `wsm_receive_indication()` strips WSM metadata and delegates the 802.11 frame to `cw1200_rx_cb()`.
- `wsm_tx_confirm()` delegates packet-id completion to `cw1200_tx_confirm_cb()`.

## Risks
- `wsm_cmd_send()` busy-waits under repeated spin lock/unlock until the previous command is done; incorrect `done` transitions can hang command submission.
- Firmware confirmations are trusted only by id matching; repeated or late responses are fatal enough to return errors and can schedule unjoin.
- Queue selection mixes power-save masks, random EDCA scoring, and state-machine side effects, so subtle lock ordering or mask bugs can starve traffic.
- Timeout paths intentionally kill BH to surface firmware lockups; false timeouts are disruptive.
- Buffer cursor macros jump to shared labels, making each command parser sensitive to label correctness and complete bounds checks.

## Test/Build Signals
- Build checks cover command wrappers, WSM struct field names, and callback signatures.
- Runtime signals include WSM debug `>>>`/`<<<` logs, command timeout errors, firmware exception dumps, scan/join completion callbacks, TX stuck messages, and queue/burst behavior.
- High-value tests include command timeout injection, firmware exception parsing, scan/join/reset commands, MIB read/write, AP multicast PS handling, WEP default-key changes, and command-vs-data arbitration under TX lock.
