# Research: sources/linux/net/atm/addr.c

## Purpose
`addr.c` manages local ATM service addresses registered on an ATM device. It supports adding, deleting, resetting, and copying address lists to userspace.

## Important APIs and Data Structures
Public APIs are `atm_reset_addr()`, `atm_add_addr()`, `atm_del_addr()`, and `atm_get_addr()`, declared in `addr.h`. Address storage uses `struct atm_dev_addr` entries linked from either `dev->local` or `dev->lecs`, selected by `enum atm_addr_type_t`.

Private helpers include `check_addr()` for `sockaddr_atmsvc` validation, `identical()` for address comparison, and `notify_sigd()` for signaling daemon notification on local-address changes.

## Control Flow
`atm_add_addr()` validates the address, locks the ATM device, rejects duplicates, allocates an entry, links it to the selected list, unlocks, and notifies signaling for local addresses. `atm_del_addr()` validates, searches, unlinks, frees, and notifies. `atm_reset_addr()` clears an entire selected list. `atm_get_addr()` snapshots the selected list under the device lock into a temporary kernel buffer, then copies to userspace.

## Dependencies
The file depends on ATM core types, the ATM signaling helper `sigd_enq()`, device spinlocks, list APIs, allocation, and `copy_to_user()`.

## Integration Points
ATM ioctl and device-management paths call these functions to maintain local and LECS address lists. Local address mutations notify the ATM signaling daemon with `as_itf_notify` so userspace can react to interface address changes.

## Risks
`atm_get_addr()` allocates while holding `dev->lock` with `GFP_ATOMIC`; large address lists increase allocation failure risk. The function returns `-E2BIG` but still copies as many bytes as fit. Address validation requires E.164 strings to be null-terminated within the expected field.

## Test and Build Signals
Build signals come from `CONFIG_ATM`. Runtime tests should cover invalid families, private-only and public addresses, duplicate add rejection, deletion of missing addresses, reset of local versus LECS lists, userspace buffer too small behavior, and signaling notifications.
