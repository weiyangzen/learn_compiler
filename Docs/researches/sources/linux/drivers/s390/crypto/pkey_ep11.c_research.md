# Research: sources/linux/drivers/s390/crypto/pkey_ep11.c

## Purpose

This file implements the EP11-specific protected-key handler for the s390 pkey framework. It recognizes EP11 AES and ECC token formats, finds suitable AP queue numbers for those tokens or key types, generates EP11 AES secure keys, converts EP11 key blobs to protected keys, and verifies EP11 key blobs. At module load it registers a `struct pkey_handler` named "PKEY EP11 handler"; at unload it unregisters that handler.

## Important APIs/Data Structures

The main integration object is `ep11_handler`, whose callbacks include `is_ep11_key`, `is_ep11_keytype`, `ep11_key2protkey`, `ep11_slowpath_key2protkey`, `ep11_gen_key`, `ep11_clr2key`, `ep11_verifykey`, `ep11_apqns4key`, and `ep11_apqns4type`.

The code inspects `struct keytoken_header`, `struct ep11keyblob`, `struct ep11kblob_header`, and `struct clearkeytoken` layouts from the pkey and zcrypt support headers. It accepts `TOKTYPE_NON_CCA` with EP11 versions `TOKVER_EP11_AES`, `TOKVER_EP11_AES_WITH_HEADER`, and `TOKVER_EP11_ECC_WITH_HEADER`; supported pkey key types are `PKEY_TYPE_EP11`, `PKEY_TYPE_EP11_AES`, and `PKEY_TYPE_EP11_ECC`.

## Control Flow

Recognition starts by validating the token header and token version. APQN discovery calls `zcrypt_wait_api_operational()` and then `ep11_findcard2()`, using wildcard card/domain values unless a caller supplied a restriction. Extractable EP11 blobs require at least `ZCRYPT_CEX7`, and the required EP11 API level is selected with `ap_is_se_guest()`.

`ep11_key2protkey()` validates the key blob with the relevant EP11 checker, discovers APQNs when the caller did not provide a specific list, and then tries each APQN until `ep11_kblob2protkey()` succeeds. `ep11_gen_key()` and `ep11_clr2key()` validate AES key type, subtype, size, and clear-key length before trying `ep11_genaeskey()` or `ep11_clr2keyblob()` across candidate APQNs. `ep11_slowpath_key2protkey()` handles clear-key tokens by generating an intermediate EP11 AES key blob and then converting it to a protected key.

## Dependencies

This file depends on the pkey handler API from `pkey_base.h`, EP11 helpers from `zcrypt_ep11misc.h`, CCA/pkey token definitions from `zcrypt_ccamisc.h`, and zcrypt readiness through `zcrypt_wait_api_operational()`. It also uses AP capability helpers such as `ap_is_se_guest()` and module AP device IDs for EP11-capable CEX4 through CEX8 cards when built as a module.

## Integration Points

The handler is consumed by the pkey core through `pkey_handler_register()`. Sysfs key generation in `pkey_sysfs.c` can reach this handler through the generic pkey generation path. EP11 request transport goes through zcrypt EP11 helpers and ultimately the zcrypt AP queue selection path.

## Risks

The code relies on token length fields and header versions before dispatching to EP11 helpers, so malformed token parsing is a key risk. Several paths use wildcard APQNs and retry across a list; errors can depend on AP bus readiness and dynamic card binding. Clear-key slowpath handling intentionally materializes an intermediate secure key and must respect `PKEY_XFLAG_NOCLEARKEY`. API-level selection differs for secure execution guests, so guest-mode changes can alter APQN discovery.

## Test/Build Signals

Build coverage requires the pkey EP11 module and the zcrypt EP11 helper interfaces. Runtime signals include successful module registration, no `PKEY_DBF_ERR` diagnostics for supported blobs, APQN discovery returning non-empty lists, and successful protected-key conversion or generation for AES-128, AES-192, and AES-256 EP11 keys. Negative tests should cover unsupported token versions, undersized buffers, invalid subtypes, `NOCLEARKEY` clear-key conversion, and no-device APQN discovery.
