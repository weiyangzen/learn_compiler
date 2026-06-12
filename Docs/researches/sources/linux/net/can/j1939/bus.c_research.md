# Research: sources/linux/net/can/j1939/bus.c

## Purpose
`bus.c` manages the J1939 ECU cache for one CAN netdevice. It stores ECU objects by NAME, maps claimed source addresses to ECUs, tracks local users of addresses/names, and implements delayed address-claim commitment.

## Important APIs/data structures
- `struct j1939_ecu` objects are allocated by `j1939_ecu_create_locked()` and released through krefs.
- `priv->ecus` is the NAME-oriented ECU list; `priv->ents[256]` is the source-address cache.
- `j1939_ecu_map_locked()` and `j1939_ecu_unmap_locked()` maintain address-to-ECU mappings and user counts.
- `j1939_ecu_timer_start()`, `j1939_ecu_timer_cancel()`, and `j1939_ecu_timer_handler()` implement the 250 ms claim delay.
- Lookup APIs include `j1939_ecu_get_by_addr()`, `j1939_ecu_get_by_name()`, and `j1939_name_to_addr()`.
- Local accounting APIs are `j1939_local_ecu_get()` and `j1939_local_ecu_put()`.

## Control flow
Address-claim processing creates or updates ECUs under `priv->lock`, then starts the delayed timer. When the timer expires, the ECU is mapped into `priv->ents[addr]`. Lookups take read locks and return kref-held ECU pointers where appropriate. Local socket bind/release calls increment or decrement address and ECU user counts so transport logic can tell whether source/destination ECUs are local.

## Dependencies
This file depends on `j1939-priv.h` for object definitions, address helpers, `j1939_priv_get/put()`, and the per-device lock. It uses hrtimers, krefs, and kernel allocation helpers.

## Integration points
`address-claim.c` drives ECU creation, timers, and mapping changes. `main.c` uses local user counts to mark incoming sk_buffs as local source/destination. `socket.c` uses local ECU accounting during bind/release.

## Risks
The map/unmap functions require `priv->lock`; violating that would corrupt the ECU cache. Reference counts are split between list ownership, mappings, timers, and local users, making double-put or leaked references possible if call order changes. The local user accounting contains TODOs about mismatched ECU address versus socket source address.

## Test/build signals
Runtime signals include successful lookup by address/name, address mapping after claim timer expiry, mapping removal on netdevice down, correct local-user counts after socket bind/release, and no warnings from attempts to map an already mapped ECU.
