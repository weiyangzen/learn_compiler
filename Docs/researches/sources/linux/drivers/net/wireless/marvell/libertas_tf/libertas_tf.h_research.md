# Research: sources/linux/drivers/net/wireless/marvell/libertas_tf/libertas_tf.h

## Purpose

This header defines the shared Libertas thinfirm driver contract used by the core mac80211 glue and bus-specific hardware backends. It collects firmware command IDs, protocol constants, private driver state, packed firmware descriptors, and function prototypes for command, transmit, receive, and device lifecycle paths.

## Important APIs/Data Structures

- `struct lbtf_ops` is the bus/backend interface: `hw_host_to_card`, `hw_prog_firmware`, and `hw_reset_device`.
- `struct lbtf_private` is the central device state. It links the bus card, `ieee80211_hw`, current `ieee80211_vif`, work items, command queues, timer state, locks, MAC/radio settings, channel/rate band data, TX skb ownership, broadcast power-save queue, and last noise reading.
- `struct txpd` and `struct rxpd` are packed firmware packet descriptors prepended to TX frames and RX frames.
- `struct cmd_header`, `struct cmd_ctrl_node`, and `cmd_ds_*` structs describe the firmware command queue and command payload formats.
- `lbtf_cmd()` and `lbtf_cmd_with_response()` wrap `__lbtf_cmd()` and infer copy-back sizes from typed command structs.

## Control Flow

- Bus code allocates or obtains hardware resources, then calls `lbtf_add_card()` with an `lbtf_ops` table.
- Core code uses the command prototypes in this header to allocate command buffers, enqueue commands, execute pending commands, process responses, and complete waiters.
- RX/TX data paths exchange firmware-framed packets through `lbtf_rx()`, `lbtf_send_tx_feedback()`, and the backend `hw_host_to_card()` hook.
- mac80211-facing state changes are translated into command helpers such as `lbtf_set_mode()`, `lbtf_set_bssid()`, `lbtf_set_channel()`, `lbtf_set_radio_control()`, `lbtf_beacon_set()`, and multicast/MAC address commands.

## Dependencies

- Linux kernel synchronization, timers, sk_buffs, lists, wait queues, and workqueues.
- mac80211/cfg80211 types from `<net/mac80211.h>`, including `ieee80211_hw`, `ieee80211_vif`, supported bands, channels, and rates.
- Ethernet constants such as `ETH_ALEN` and `ETH_FRAME_LEN`.
- Local debug definitions from `deb_defs.h`.

## Integration Points

- The header is the ABI between `main.c`, command implementation files, and transport files such as USB support.
- Firmware command constants map directly to Marvell thinfirm host commands, so structure layout and endian annotations are part of the device protocol.
- `lbtf_private` fields are consumed by mac80211 callbacks, command response handling, and backend interrupt/event processing.
- Exported lifecycle and RX/TX feedback prototypes let bus-specific modules drive the shared core without depending on core-internal static functions.

## Risks

- Packed command and descriptor structs must match firmware exactly; padding or endian mistakes break device communication.
- `lbtf_cmd()` changes `hdr.size` before calling `__lbtf_cmd()`, so callers must initialize command structs consistently.
- `lbtf_private` uses both a mutex and spinlock-protected fields; using the wrong lock around command or TX state can race workqueue and interrupt paths.
- `LBS_UPLD_SIZE`, command buffer sizes, beacon size, and multicast list limits are fixed protocol assumptions.

## Test/Build Signals

- Compile coverage comes from building the Libertas thinfirm driver and any enabled transport that includes this header.
- Sparse/endian checking should validate the annotated little-endian fields in firmware-facing structs.
- Runtime signals include successful firmware programming, `CMD_GET_HW_SPEC` response parsing, command timeout/retry behavior, TX feedback, and mac80211 registration.
