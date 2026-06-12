# Research: sources/linux/net/bluetooth/eir.h

## Purpose
`eir.h` declares EIR and LE advertising data builders and provides inline helpers for appending and locating AD/EIR fields.

## Important APIs/data structures
Declared functions include `eir_create()`, `eir_create_adv_data()`, `eir_create_scan_rsp()`, `eir_create_per_adv_data()`, `eir_append_local_name()`, `eir_append_appearance()`, `eir_append_service_data()`, and `eir_get_service_data()`. Inline helpers are `eir_precalc_len()`, `eir_append_data()`, `eir_append_le16()`, `eir_skb_put_data()`, and `eir_get_data()`.

## Control flow
Append helpers write the length byte, type byte, and payload, returning the updated offset. `eir_skb_put_data()` reserves space in an skb and writes the AD field. `eir_get_data()` iterates length-prefixed fields until it finds the requested type, detects zero terminators, rejects zero-length payloads, and returns a pointer to payload bytes.

## Dependencies
It includes `<linux/unaligned.h>` for little-endian writes. Callers must have declarations for `struct hci_dev`, `struct sk_buff`, and basic Bluetooth EIR constants through surrounding Bluetooth headers.

## Integration points
`eir.c` uses these helpers to build advertising and scan-response data. Other Bluetooth code can use `eir_get_data()` to inspect user-supplied advertising data before appending managed fields.

## Risks
Most inline append helpers do not perform capacity checks themselves; callers must check buffer size before calling. `eir_skb_put_data()` warns if a field would exceed one-byte EIR length encoding but still writes after reserving skb space. Parsers return interior pointers into caller-owned buffers, so lifetime and mutability remain with the caller.

## Test/build signals
Useful tests include AD field append lengths, parsing fields with zero terminators or truncated lengths, and building data at maximum one-byte length boundaries.
