# Research: sources/linux/net/bluetooth/eir.c

## Purpose
`eir.c` builds and parses Bluetooth Extended Inquiry Response and LE advertising data. It appends names, appearance, service data, UUID lists, advertising flags, TX power, periodic advertising data, scan response data, and service-data lookups.

## Important APIs/data structures
Public functions are `eir_append_local_name()`, `eir_append_appearance()`, `eir_append_service_data()`, `eir_create()`, `eir_create_per_adv_data()`, `eir_create_adv_data()`, `eir_create_scan_rsp()`, and `eir_get_service_data()`. It uses `struct hci_dev`, `struct bt_uuid`, `struct adv_info`, and management advertising flags.

## Control flow
Classic EIR creation appends local name, inquiry TX power, device ID, and UUID16/32/128 lists, marking UUID lists as partial if buffer space runs out. LE advertising data creation optionally finds a specific advertising instance, computes instance flags, avoids duplicating user-provided flags, adds managed discovery flags and no-BR/EDR when appropriate, copies user advertising data, and optionally appends TX power. Scan response creation either builds default appearance/name data or uses instance scan response data plus requested appearance/name. Service-data parsing repeatedly finds `EIR_SERVICE_DATA` fields and returns the payload for a matching 16-bit UUID.

## Dependencies
It depends on Bluetooth HCI core state, management flag helpers, EIR constants, unaligned access helpers, and inline helpers from `eir.h`.

## Integration points
HCI advertising and inquiry setup code outside this subset calls these builders before sending HCI commands. The helper functions in `eir.h` are shared by builders and other Bluetooth code that appends or parses AD structures.

## Risks
Advertising buffers are size-limited, so every append must check available space. UUID list builders alter the EIR type from complete to partial when truncated. `eir_get_service_data()` assumes service data begins with a 16-bit UUID and subtracts two bytes from the data length, so malformed one-byte service data would underflow if `eir_get_data()` allowed it; current helper rejects zero-length data but not specifically lengths under two.

## Test/build signals
Runtime signals include generated EIR/advertising lengths within controller limits, no duplicated flags when userspace supplies them, correct short versus complete name selection, and successful parsing of service data fields. Build is part of the Bluetooth core object.
