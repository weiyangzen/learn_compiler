# Research: sources/linux/include/net/bluetooth/iso.h

## Purpose

This header defines the Bluetooth ISO socket address contract for isochronous LE audio/data links. It provides default MTU and broadcast ISO address structures.

## Important APIs/Data Structures

`ISO_DEFAULT_MTU` is 251 and `ISO_MAX_NUM_BIS` is `0x1f`. `struct sockaddr_iso_bc` stores broadcast address data: broadcaster address, address type, SID, number of BIS indexes, and the BIS index array. `struct sockaddr_iso` contains socket family, peer address, peer address type, and a flexible array of broadcast address descriptors.

## Control Flow

The header has no executable control flow. ISO socket code uses `sockaddr_iso` for bind/connect address exchange and reads optional broadcast descriptors for BIS/BIG synchronization or broadcast setup.

## Dependencies

It depends on Bluetooth address type definitions from the surrounding Bluetooth headers and standard socket address family types.

## Integration Points

The ISO protocol module declared in `bluetooth.h`, HCI ISO connection helpers in `hci_core.h` and `hci_sync.h`, and HCI ISO wire definitions in `hci.h` use these address concepts. Broadcast ISO paths connect the socket-level BIS selection to HCI BIG/BIS procedures.

## Risks

The flexible array in `sockaddr_iso` requires callers to validate supplied sockaddr length before reading broadcast descriptors. `bc_num_bis` must not exceed `ISO_MAX_NUM_BIS`. Address type handling must match LE public/random semantics used by HCI.

## Test/Build Signals

Build signals include `CONFIG_BT_LE` and ISO socket builds. Runtime signals include ISO socket bind/connect, unicast CIS addressing, broadcast BIS selection, length validation for flexible broadcast addresses, and default MTU behavior.
