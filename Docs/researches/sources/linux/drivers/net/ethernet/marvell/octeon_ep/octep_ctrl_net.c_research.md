# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_net.c

## Purpose

This file implements the typed Octeon EP network control protocol on top of the raw control mailbox. It sends host-to-firmware requests for link state, RX state, MAC address, MTU, interface stats, link info, firmware info, device removal, and offloads, and it processes firmware responses and notifications.

## Important APIs and Data Structures

- `OCTEP_CP_VERSION_CURRENT` declares host protocol version 1.0.0.
- `octep_ctrl_net_h2f_cmd_versions` and `octep_ctrl_net_f2h_cmd_versions` gate commands by protocol version.
- `init_send_req()` fills mailbox request headers, message IDs, scatter-gather metadata, and optional VF identity.
- `octep_send_mbox_req()` sends through `octep_ctrl_mbox_send()` and optionally waits on `oct->ctrl_req_wait_q` for a matching response.
- Public APIs include init/uninit, get/set link status, set RX state, get/set MAC, get/set MTU, get interface stats, get/set link info, get firmware info, send device-remove, set offloads, and receive firmware messages.
- `process_mbox_resp()` matches responses to `struct octep_ctrl_net_wait_data` entries on `oct->ctrl_req_wait_list`.
- `process_mbox_notify()` handles firmware-to-host link status and routes VF notifications to PF/VF mailbox code.

## Control Flow

Initialization creates the wait queue/list, initializes the raw mailbox, logs host/firmware protocol versions, and stores the firmware stats offset. Each request builds a stack `octep_ctrl_net_wait_data`, writes the command-specific payload, sends it, and if requested waits up to 500 ms for `process_mbox_resp()` to copy the response and set `done`. Firmware receive polling repeatedly calls `octep_ctrl_mbox_recv()` until empty; responses wake waiters, while notifications update carrier state or forward VF messages. Uninit sends a device-remove notification, marks outstanding waits done, wakes waiters, and uninitializes the raw mailbox.

## Dependencies

The file depends on `octep_config.h`, `octep_main.h`, `octep_ctrl_net.h`, `octep_pfvf_mbox.h`, and the raw mailbox API. It uses Linux wait queues, lists, atomics, PCI device logging, netdevice carrier APIs, and Ethernet address helpers.

## Integration Points

Netdevice operations call these APIs when changing MAC, MTU, link settings, offloads, or carrier state. EtHTool uses get interface stats and get/set link info. Hardware OEI mailbox events schedule receive processing, and PF/VF code receives VF-scoped notifications through `octep_pfvf_notify()`.

## Risks

The wait-list manipulation is not protected by an explicit lock in this file, so it relies on surrounding serialization and receive context assumptions. Response wait handling treats timeout or unsuccessful replies as `-EAGAIN`; interrupted waits are not distinctly reported. Command version gating indexes version arrays by command without local bounds checks, so malformed command values would be unsafe if introduced. Stack-allocated wait data is placed on a list while waiting; all exit paths must remove it before returning.

## Test and Build Signals

Build signals include successful linking with raw mailbox, PF/VF mailbox, and common driver symbols. Runtime signals include control mailbox init logs, successful firmware get/set commands, ethtool stats/link settings working, carrier changes on firmware link notifications, VF notifications routed correctly, and clean uninit without stuck waiters.
