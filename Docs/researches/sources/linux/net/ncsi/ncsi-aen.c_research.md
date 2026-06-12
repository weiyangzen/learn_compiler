# Research: sources/linux/net/ncsi/ncsi-aen.c

## Purpose

This file handles NC-SI asynchronous event notifications. AEN packets report link status changes, configuration-required events, and host network controller driver status changes outside the ordinary command/response flow.

## Important APIs and Data Structures

The public entry point is `ncsi_aen_handler()`. Local dispatch is defined by `struct ncsi_aen_handler`, mapping AEN type to payload size and handler function. Handled packet layouts come from `ncsi-pkt.h`: `struct ncsi_aen_pkt_hdr`, `struct ncsi_aen_lsc_pkt`, `struct ncsi_aen_cr_pkt`, and `struct ncsi_aen_hncdsc_pkt`.

The handlers update `struct ncsi_channel`, `struct ncsi_channel_mode`, package/channel links, and `struct ncsi_dev_priv` queue/reset flags.

## Control Flow

`ncsi_rcv_rsp()` in `ncsi-rsp.c` routes packets with type `NCSI_PKT_AEN` to `ncsi_aen_handler()`. The handler finds the type-specific entry, validates revision, payload length, and checksum, then calls the selected function and consumes the skb.

`ncsi_aen_handler_lsc()` updates link mode status and OEM status. In single-package/single-channel operation, link-down events reshuffle the channel queue and trigger `ncsi_process_next_channel()`. In multi-package or multi-channel operation, it may reset the device when the last link disappears, fail over Tx, restore Tx to a preferred channel, or switch Tx from a down channel to a newly linked channel.

`ncsi_aen_handler_cr()` marks an active channel inactive/invisible, disables Tx mode, queues it for reconfiguration, and processes the next channel. `ncsi_aen_handler_hncdsc()` records host driver status in the link mode data array.

## Dependencies

The file depends on NC-SI packet definitions, private state from `internal.h`, response-command checksum calculation from `ncsi-cmd.c`, and management helpers such as `ncsi_find_package_and_channel()`, `ncsi_stop_channel_monitor()`, `ncsi_process_next_channel()`, `ncsi_reset_dev()`, `ncsi_channel_is_last()`, `ncsi_channel_has_link()`, and `ncsi_update_tx_channel()`.

## Integration Points

AEN handling is the runtime feedback path for `ncsi-manage.c`. It updates link state used by channel selection and monitoring, feeds channel reconfiguration after firmware configuration-required events, and controls Tx failover in multi-channel or hardware-arbitrated setups.

## Risks

AEN events race with configuration, suspend, reset, and channel monitor timers. The code uses channel and device spinlocks but still depends on list membership checks such as `list_empty(&nc->link)` to avoid double-queueing. Link state transitions are ignored when the channel is already queued, which prevents duplicate work but can hide rapid link flaps. Checksum-zero packets are accepted per spec, so malformed devices can still influence state if revision and length match.

## Test and Build Signals

Build signals require `CONFIG_NET_NCSI=y`. Runtime tests should inject or observe LSC, CR, and HNCDSC AENs, including checksum-valid, checksum-zero, bad-length, inactive-channel, single-channel failover, multi-channel Tx switch, and preferred-channel restoration cases. Expected signals include netdev debug/warn logs, link callback invocation through management, and no duplicate channel queue entries.
