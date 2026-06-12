# Research: sources/linux/drivers/s390/crypto/pkey_sysfs.c

## Purpose

This file defines the pkey module's read-only binary sysfs attributes for generating fresh protected or secure key tokens. It exposes grouped attributes for protected keys, CCA data keys, CCA cipher keys, and EP11 AES keys. Each read produces a new key token and intentionally rejects partial reads.

## Important APIs/Data Structures

The exported object is `pkey_attr_groups`, an array of four attribute groups: `protkey`, `ccadata`, `ccacipher`, and `ep11`. Attribute readers use token structs such as `struct protaeskeytoken`, `struct protkeytoken`, `struct pkey_protkey`, `struct pkey_seckey`, `struct secaeskeytoken`, and `struct cipherkeytoken`.

The helper `sys_pkey_handler_gen_key()` wraps `pkey_handler_gen_key()`. If key generation returns `-ENODEV`, it asks the pkey core to request handler modules and retries once.

## Control Flow

Protected-key attributes call `pkey_protkey_aes_attr_read()`, `pkey_protkey_aes_xts_attr_read()`, or `pkey_protkey_hmac_attr_read()`. These validate `off == 0` and adequate `count`, build a token header, and call the generic pkey handler generation path with `PKEY_TYPE_PROTKEY`.

CCA data and CCA cipher attributes follow the same one-shot read model but request `PKEY_TYPE_CCA_DATA` or `PKEY_TYPE_CCA_CIPHER`. XTS variants generate two independent tokens. EP11 attributes request `PKEY_TYPE_EP11_AES` and pad the returned key blob to `MAXEP11AESKEYBLOBSIZE`; XTS variants return two padded blobs.

## Dependencies

This file depends on Linux sysfs binary attributes, pkey core interfaces from `pkey_base.h`, CCA token constants from `zcrypt_ccamisc.h`, and EP11 token sizing from `zcrypt_ep11misc.h`. Actual key generation is delegated to whichever pkey handler can satisfy the requested key type and subtype.

## Integration Points

`pkey_attr_groups` is intended to be installed by the pkey core device or module setup. Reads can dispatch to the PCKMO, CCA, or EP11 handlers depending on requested group and available hardware. Module autoload is triggered through `pkey_handler_request_modules()` when no handler is initially available.

## Risks

Every read generates new key material, so partial-read handling is deliberately unsupported and must remain strict. The code assumes the caller supplies buffers as large as the declared binary attribute size. XTS attributes return paired independent tokens; consumers must treat them as two key halves. Since generation is delegated, sysfs behavior can vary by loaded handlers and hardware availability.

## Test/Build Signals

Build coverage requires pkey base declarations plus CCA and EP11 token definitions. Runtime checks should read each binary attribute with exact size and verify returned byte counts. Negative tests should try nonzero offsets and undersized reads. Useful hardware-dependent signals include successful protected-key reads through PCKMO, successful CCA and EP11 reads when AP resources are available, and `-ENODEV` when no suitable handler or hardware exists after the module-request retry.
