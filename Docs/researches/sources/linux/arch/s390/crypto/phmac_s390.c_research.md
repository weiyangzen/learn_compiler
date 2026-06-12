# Research: sources/linux/arch/s390/crypto/phmac_s390.c

## Purpose
This file implements protected-key HMAC on s390. It combines CPACF KMAC operations with pkey-managed protected keys and a crypto engine so that HMAC over SHA-224, SHA-256, SHA-384, and SHA-512 can run using protected key material rather than cleartext keys alone.

## Important APIs/Data Structures
Important structures are phmac_protkey, phmac_tfm_ctx, kmac_sha2_ctx, phmac_req_ctx, and hmac_clrkey_token. The phmac_algs[] table registers four ahash algorithms through the S390_ASYNC_PHMAC_ALG macro, and important entry points include phmac_setkey, init, update, final, finup, digest, export, import, phmac_do_one_request, s390_phmac_init, and s390_phmac_exit. State is also coordinated through PK_STATE_* values and an engine pointer phmac_crypto_engine.

## Control Flow
setkey stores input material and may synthesize or hash clear-key tokens depending on configuration, then may trigger protected-key conversion immediately. update and final paths try to execute directly when no engine handoff is already active; otherwise they queue onto the crypto engine and complete asynchronously through phmac_do_one_request. The conversion path refreshes protected keys when needed, and the request context tracks buffered partial blocks and digest state across update, final, and import/export flows.

## Dependencies
It depends on CPACF KMAC and KLMD support, the pkey subsystem, crypto engine infrastructure, internal hash APIs, SHA-2 helpers, the pseudo misc device framework, and CPU feature probing. A module parameter also controls whether clear key material is permitted.

## Integration Points
The Makefile builds it under CONFIG_CRYPTO_PHMAC_S390. It integrates at the generic crypto ahash layer using names like phmac(sha256), while the pseudo device and engine exist to support asynchronous or sleepable operations.

## Risks
As with paes_s390.c, protected-key state management is the central risk, especially because key conversion may race with in-flight requests. The code also has to reconcile generic ahash streaming semantics with hardware block handling and protected-key refresh logic, which makes partial-update correctness important.

## Test/Build Signals
Registration of the per-digest algorithms, successful startup of the crypto engine, and correct generic crypto self-test behavior are the main signals. The debug logs during init also show exactly which algorithms became available on the current hardware.
