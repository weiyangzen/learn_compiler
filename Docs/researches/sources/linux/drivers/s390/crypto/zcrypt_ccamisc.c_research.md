# Research: sources/linux/drivers/s390/crypto/zcrypt_ccamisc.c

## Purpose
This file implements CCA helper services used by zcrypt and pkey for IBM s390 crypto adapters. It validates CCA secure key token layouts, builds CCA CPRBX requests, sends them through `zcrypt_send_cprb()`, parses adapter replies, derives protected keys, queries CCA facility state, and selects APQNs that satisfy card/domain/master-key constraints.

## Important APIs/Data Structures
Exported APIs include `cca_check_secaeskeytoken()`, `cca_check_secaescipherkey()`, `cca_check_sececckeytoken()`, `cca_genseckey()`, `cca_clr2seckey()`, `cca_sec2protkey()`, `cca_gencipherkey()`, `cca_clr2cipherkey()`, `cca_cipher2protkey()`, `cca_ecc2protkey()`, `cca_query_crypto_facility()`, `cca_get_info()`, and `cca_findcard2()`. Internal structures model CCA KG, CM, USK, GK, IP, AU, and FQ parameter blocks. The file uses a 16 KiB CPRB mempool for `ZCRYPT_XFLAG_NOMEMALLOC` paths and a preallocated `zcrypt_device_status_ext` array protected by `dev_status_mem_mutex`.

## Control Flow
Most operations allocate paired request/reply CPRBX buffers via `alloc_and_prep_cprbmem()`, populate a command-specific parameter block, wrap it in an `ica_xcRB` with `prep_xcrb()`, call `zcrypt_send_cprb()`, inspect `ccp_rtcode`/`ccp_rscode`, then copy or validate returned key material. `cca_clr2cipherkey()` is multi-step: it creates a skeleton token, imports random material, XOR-adds clear material, XOR-adds the random material again, and completes the token. `cca_findcard2()` scans the device status table, filters online CCA queues, fetches `cca_info`, applies master-key and hardware filters, and fills the caller APQN array.

## Dependencies
The file depends on Linux memory helpers, mempools, random bytes, exported symbol support, `asm/zcrypt.h`, `asm/pkey.h`, `ap_bus.h`, `zcrypt_api.h`, `zcrypt_debug.h`, `zcrypt_msgtype6.h`, and token structures from `zcrypt_ccamisc.h`.

## Integration Points
The helper layer is consumed by pkey/zcrypt callers and by CEX queue sysfs code that displays CCA information. All adapter interactions flow through `zcrypt_send_cprb()`. Initialization and teardown are exposed as `zcrypt_ccamisc_init()` and `zcrypt_ccamisc_exit()`.

## Risks
The code handles sensitive clear-key and protected-key material, so scrub flags on `free_cprbmem()` are security-critical. Variable parameter block construction is length-sensitive and depends on packed layouts. `cca_findcard2()` serializes access to a fixed 128 by 128 status buffer, which assumes current AP addressing limits. Several reply checks collapse adapter errors to `-EIO`, so diagnostics rely heavily on debug logs.

## Test/Build Signals
`EXPORT_SYMBOL()` marks these helpers as link-time API surface. Build success depends on CCA structures from the included headers and the zcrypt core providing `zcrypt_mempool_threshold`, `zcrypt_send_cprb()`, and status APIs. Practical tests need CCA-capable AP queues; non-hardware testing can still compile-check packed layout usage and error paths.
