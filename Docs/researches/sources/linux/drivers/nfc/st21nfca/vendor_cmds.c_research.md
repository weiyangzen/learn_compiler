# Research: sources/linux/drivers/nfc/st21nfca/vendor_cmds.c

## Purpose

This file implements ST21NFCA proprietary NFC vendor commands for HCI device management, factory mode, parameter access, firmware/data loading, reset, field generation, and loopback testing.

## Important APIs/Data Structures

- `st21nfca_vendor_cmds` is the command table registered with `nfc_hci_set_vendor_cmds`.
- `struct get_param_data` carries HCI gate and parameter IDs.
- `st21nfca_hci_loopback_event_received` captures asynchronous loopback event data and completes a waiter.
- `struct st21nfca_vendor_info` stores loopback completion and received skb in the shared state.

## Control Flow

Initialization sets up the loopback completion and registers the vendor command table. Most HCI DM handlers forward userspace data to the device-management gate and optionally package returned skbs into vendor replies. Factory mode toggles a quirk bit on the HCI device. Reset sends an async reset command, restarts the NFC LLC, and returns status. Loopback reinitializes completion state, sends a loopback event, waits for the matching event handler to store the returned skb, verifies the echoed length, and replies to userspace.

## Dependencies

The file depends on NFC vendor command APIs, generic netlink attributes, NFC HCI helpers, NFC LLC start/stop, and local ST21NFCA state/constants.

## Integration Points

`core.c` calls `st21nfca_vendor_cmds_init` after registering the HCI device. HCI event routing sends loopback-gate events to `st21nfca_hci_loopback_event_received`. Factory mode affects secure-element discovery in `se.c`.

## Risks

Loopback waits interruptibly but does not check the wait return before inspecting state. Many command handlers forward raw userspace payloads with minimal length validation. Reset restarts the LLC immediately after async command submission, so timing depends on controller behavior.

## Test/Build Signals

Build signals include vendor subcommand constants resolving from the shared header and `nfc_hci_set_vendor_cmds` linkage. Runtime signals include successful factory-mode toggles, HCI DM get-data/get-info replies, get-param replies, loopback echo replies, reset with LLC restart, and field-generator command acceptance.
