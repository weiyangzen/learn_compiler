# Research: sources/linux/drivers/net/can/usb/kvaser_usb/kvaser_usb_hydra.c

## Purpose
`kvaser_usb_hydra.c` implements the Kvaser Hydra/Minihydra protocol backend used by the common Kvaser USB core. It handles fixed and extended Hydra command formats, channel-to-hardware-endpoint mapping, software/card/capability discovery, CAN/CAN FD transmit and receive translation, hardware timestamps, bus state/error reporting, LED control, and chip lifecycle commands.

## Important APIs and Data Structures
The file defines many packed command payload structures under `struct kvaser_cmd` and `struct kvaser_cmd_ext`, including map-channel, card info, software info/details, capabilities, error events, chip state events, busparams, LED action, classic RX/TX/ACK, and extended CAN FD RX/TX/ACK commands.

`struct kvaser_usb_dev_card_data_hydra` from the shared header stores Hydra-specific channel-to-HE mappings, SYSDBG HE address, transaction id state, and a leftover buffer for split extended commands. `struct kvaser_usb_net_hydra_priv` stores pending get-busparams type per channel. The backend exports `kvaser_usb_hydra_dev_ops` for the core.

Important helpers include transaction id setters/getters, destination/source HE address setters, `kvaser_usb_hydra_cmd_size()`, `kvaser_usb_hydra_wait_cmd()`, `kvaser_usb_hydra_ktime_from_cmd()`, frame-to-command converters, and command handlers for RX, TX ACK, state, and error events.

## Control Flow
Core probe calls Hydra endpoint setup, then `kvaser_usb_hydra_init_card()`, which initializes transaction/leftover state and maps CAN and SYSDBG channels through router commands. Software info provides firmware TX depth; software details choose clock/bittiming config, discover FD, non-ISO, extended command, and extended capability support; card info fills EAN, serial, revision, and channel count; capability discovery adds listen-only, error-reporting, and one-shot support.

At channel initialization, the backend allocates per-channel Hydra private state. Opening a netdevice goes through common core operations that call Hydra set-opt-mode and start-chip. Start, stop, flush, and get-busparams send commands and wait on completions filled by RX command handlers.

RX bulk dispatch must parse both standard commands and extended commands that can cross USB transfer boundaries. Complete commands are routed through `kvaser_usb_hydra_handle_cmd_std()` or `_ext()`. RX CAN commands allocate classic or CAN FD SKBs, set hardware timestamps, translate IDs/flags/DLCs, update stats, and deliver via `netif_rx()`. TX acknowledge commands recover the echo context by transaction id, stamp echo SKBs, update stats, release the context, and wake the netdev queue. Error and chip-state events update SocketCAN state, bus counters, bus-off behavior, and optional error SKBs.

## Dependencies
This backend depends on the common Kvaser USB core for USB bulk send/receive helpers, async command submission, TX context ownership, and netdevice lifecycle. It depends on SocketCAN helpers for CAN/CAN FD SKB allocation, echo, error frames, state changes, and bus-off handling. It also depends on the shared timestamp conversion helpers and device config structure from `kvaser_usb.h`.

## Integration Points
`kvaser_usb_hydra_dev_ops` is the integration surface consumed by `kvaser_usb_core.c`. Product IDs in the core select this ops table. Devlink metadata is populated here through card/software discovery fields stored on `struct kvaser_usb`. SocketCAN ctrlmode support is extended based on Hydra software flags and capability commands.

## Risks
Extended commands may be split across USB transfers; leftover buffering must validate lengths and avoid overflow. Transaction id management is shared across channels and wraps, so ACK-to-context mapping depends on firmware and core using compatible modulo behavior. Error state translation handles firmware states that do not map perfectly to SocketCAN states. CAN FD support depends on software flags and extended command capability; sending an FD frame without the right mode would produce wrong command layout. Several control paths wait on completions that require RX URBs to be active and command replies to be parsed.

## Test and Build Signals
Build signals include successful compilation with `kvaser_usb_hydra_dev_ops` linked into the Kvaser module. Runtime signals include successful endpoint detection at Hydra fixed addresses, channel mapping replies, firmware/card metadata in devlink, CAN FD and non-ISO ctrlmodes appearing when firmware advertises them, correct RX/TX for classic and FD frames, hardware timestamps on SKBs, one-shot failure reporting, bus-off recovery behavior, and no format errors under high RX load with split extended commands.
