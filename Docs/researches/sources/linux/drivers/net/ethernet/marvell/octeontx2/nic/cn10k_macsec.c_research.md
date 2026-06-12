# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_macsec.c

## Purpose

This file implements CN10K MACsec hardware offload through the MCS block. It allocates MCS resources, programs SecY/SC/SA/flow hardware tables through AF mailbox messages, implements Linux `macsec_ops`, handles PN wrap events, synchronizes hardware stats into MACsec stats structures, and frees MCS resources at teardown.

## Important APIs/Data Structures

- `cn10k_mcs_init()` enables `NETIF_F_HW_MACSEC`, assigns `netdev->macsec_ops`, allocates `struct cn10k_mcs_cfg`, and configures PN wrap interrupts.
- `cn10k_mcs_free()` frees all TX/RX SecY resources and driver state.
- `cn10k_mcs_ops` implements MACsec callbacks for device open/stop, SecY add/update/delete, TX/RX SA add/update/delete, RXSC add/update/delete, and stats queries.
- Resource helpers allocate/free MCS `FLOWID`, `SC`, `SECY`, and `SA` IDs through mailbox requests.
- Programming helpers write RX/TX SecY policies, flow IDs, SC CAM entries, keys, SA policies, packet numbers, and SA-to-SC links.
- `cn10k_handle_mcs_event()` maps hardware PN wrap events back to a software SecY/SA and calls `macsec_pn_wrapped()`.

## Control Flow

Initialization exits early unless `CN10K_HW_MACSEC` is set. Otherwise it allocates config state, initializes TXSC/RXSC lists, exposes hardware MACsec capability, registers ops, and sends an interrupt configuration mailbox request for TX packet XPN equal-zero events.

When a SecY is added, the driver allocates TX-side flow, SC, and SecY resources, records the software SecY, and programs hardware immediately if the MACsec netdev is running. TXSA/RXSA add paths allocate hardware SA IDs, copy keys/salts/SSCI values into driver state, and program policies, packet numbers, and links when running. RXSC add paths allocate RX flow/SC resources and program flow matching and SC CAM state. Open/stop callbacks enable or disable the relevant flow IDs. Delete callbacks disable flow/SA state, free resources, remove list entries, and free software wrappers.

Stats callbacks read MCS counters through mailbox messages, fold them into MACsec stats fields, and handle Linux MACsec validation/replay semantics when classifying counters.

## Dependencies

- Built only when `CONFIG_MACSEC` adds `cn10k_macsec.o`.
- Includes Linux rtnetlink/bitfield support, AES helpers, and `otx2_common.h`.
- Depends on MACsec core types and operations, MCS mailbox message definitions, kernel lists, RCU dereference helpers, and netdev feature flags.
- Uses AES ECB encryption of a zero block to generate the GCM hash subkey.

## Integration Points

- MACsec core calls `cn10k_mcs_ops` through `netdev->macsec_ops`.
- AF mailbox handlers allocate/free MCS resources, write hardware tables, configure interrupts, clear/read stats, and enable/disable flow IDs.
- NIC interrupt/event handling calls `cn10k_handle_mcs_event()` for MCS notifications.
- Netdev feature negotiation exposes `NETIF_F_HW_MACSEC` when hardware capability is present.

## Risks

- Resource allocation spans multiple hardware object types; partial failures must unwind in the right order or leak MCS IDs.
- Several add paths return after a programming error without undoing earlier allocations in the visible path, so repeated failures can exhaust resources.
- Key material is copied into driver state; lifetime and cleanup must avoid stale sensitive data.
- List lookups are linear and assume MACsec core serialization around ops; unexpected concurrent mutation would be unsafe.
- PN wrap handling searches TXSC entries and SA IDs; duplicate/stale IDs can notify the wrong software SA.
- Stats are accumulated for some RX counters, so reset/clear semantics must match MACsec expectations.

## Test/Build Signals

- Build signal: `CONFIG_MACSEC` compiles this file into the PF driver and resolves MCS mailbox symbols.
- Runtime signal: `NETIF_F_HW_MACSEC` is exposed on capable hardware, MACsec devices can add SecY/SC/SA objects, encrypted/protected traffic passes, and stats update.
- Failure signal: "Failed to allocate/free" MCS resource messages, unsupported ICV/key lengths, MACsec setup returning `-ENOSPC`, or PN wrap events not reaching MACsec core indicate problems here.
