# Research: sources/linux/drivers/s390/crypto/pkey_base.h

## Purpose
`pkey_base.h` defines protected-key shared constants, token layouts, key-size helpers, debug macros, and the pkey handler registry contract used by the pkey API and handler modules.

## Important APIs/Data Structures
Key structures are `struct protkeytoken`, `struct protaeskeytoken`, `struct clearkeytoken`, and `struct pkey_handler`. Constants include `KEYBLOBBUFSIZE`, `PROTKEYBLOBBUFSIZE`, `MAXAPQNSINLIST`, and `AES_WK_VP_SIZE`. Inline helpers map AES/keytype values to sizes. Handler callbacks cover key recognition, key-to-protected-key conversion, generation, clear-to-key conversion, verification, and APQN lookup.

## Control Flow
Handlers register a `struct pkey_handler` with the base module. API calls dispatch to matching handlers by key blob or key type, then call the relevant callback. The header also declares pkey misc-device init/exit and sysfs attribute groups.

## Dependencies
It depends on Linux types, s390 debug support, and public s390 pkey UAPI definitions from `asm/pkey.h`.

## Integration Points
`pkey_base.c` implements the registry and dispatch wrappers. `pkey_api.c` uses the wrappers for `/dev/pkey` ioctls. `pkey_cca.c` fills a handler for CCA key material.

## Risks
Handler `is_supported_key()` and `is_supported_keytype()` are explicitly called under RCU read lock and must not sleep. Buffer-size constants bound user-copy and internal key handling.

## Test/Build Signals
Build signals include pkey base, API, sysfs, and handler modules compiling against this contract. Runtime signals include handler registration, correct key-size mapping, and successful dispatch to the appropriate key handler.
