# Research: sources/linux/net/ceph/crypto.h

## Purpose
Declares libceph crypto key structure, size limits, crypto helper APIs, and armor helper prototypes.

## Important APIs and Data Structures
Defines `CEPH_MAX_KEY_LEN`, `CEPH_MAX_CON_SECRET_LEN`, and `struct ceph_crypto_key`. The key structure includes crypto type, creation timestamp, raw key bytes, and a union for AES skcipher transform or AES256KRB5 HMAC/enctype/AEAD transforms. Function prototypes cover key prepare/clone/decode/unarmor/destroy, crypt buffer sizing/offset, HMAC, crypto init/shutdown, and armor/unarmor.

## Control Flow
The header has no executable flow, but callers follow a lifecycle: zero key, decode or clone, prepare with key usages, use crypt/HMAC helpers, then destroy.

## Dependencies
Includes SHA2 crypto definitions, Ceph types, and Ceph buffer definitions. It is guarded by `_FS_CEPH_CRYPTO_H`.

## Integration Points
Included by `crypto.c`, `auth_x.c`, and `ceph_common.c`. The constants constrain decoded keys and connection secrets in authentication code.

## Risks
The union assumes only one crypto backend is active per key type. New crypto types require synchronized updates in the struct, `crypto.c` dispatchers, Kconfig selections, and all auth key-usage callers.

## Test/Build Signals
Compilation of crypto/auth/common files is the direct signal. Runtime coverage should follow the lifecycle for AES, AES256KRB5, and none keys, including connection-secret length limits.
