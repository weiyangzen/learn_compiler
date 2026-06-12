# Research: sources/linux/net/nfc/digital.h

## Purpose
`digital.h` is the private header for the NFC Digital protocol stack, declaring command types, protocol constants, CRC helpers, polling/listen callbacks, target discovery, ISO-DEP/NFC-DEP helpers, and data-exchange callback state shared by the digital source files.

## Important APIs/data structures
- `struct digital_data_exch` stores an upper-layer data exchange callback and context across asynchronous digital commands.
- `digital_send_cmd()` queues low-level initiator/target commands.
- `digital_in_send_cmd()` and `digital_tg_send_cmd()` are inline wrappers for common command types.
- `digital_skb_add_crc*()` and `digital_skb_check_crc*()` provide NFC-A, NFC-B, NFC-F, and no-CRC variants.
- Initiator polling prototypes cover SENS_REQ, SENSB_REQ, SENSF_REQ, ISO15693 inventory, ATR/DEP, ISO-DEP SOD, MIFARE response parsing, and `digital_target_found()`.
- Target-mode prototypes cover listen flows, SENS/SENSF/ATR/MD receive handlers, DEP response send, and RF technology listeners.

## Control flow
This header has no direct runtime control flow. It defines the callable surface between `digital_core.c`, `digital_technology.c`, and `digital_dep.c`.

## Dependencies
It depends on public NFC digital and NFC core headers plus CRC implementations from `crc-ccitt` and `crc-itu-t`. It assumes the `struct nfc_digital_dev` layout and operation types from `<net/nfc/digital.h>`.

## Integration points
`digital_core.c` owns command queuing, polling orchestration, and NFC core ops. `digital_technology.c` implements technology activation and target discovery. `digital_dep.c` implements NFC-DEP activation and data exchange. Drivers see the public digital API while these internals share this header.

## Risks
CRC capability macros must match driver behavior; mismatches can cause false protocol failures or missing CRC protection. Command type constants must match `digital_send_cmd()` dispatch. Shared prototypes encode asynchronous ownership expectations for skb and callback contexts.

## Test/build signals
Build signals include all digital objects compiling against the same prototypes. Runtime signals include correct CRC add/check behavior per RF technology, polling/listen command dispatch, target discovery, ISO-DEP wrapping, and NFC-DEP data exchange.
