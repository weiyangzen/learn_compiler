# Research: sources/linux/include/linux/ccp.h

## Purpose
Declares the AMD Cryptographic Coprocessor command interface for queuing hardware crypto operations across AES, XTS-AES, SHA, 3DES, RSA, passthrough, and ECC engines.

## Important APIs/Data Structures
Top-level APIs are `ccp_present()`, `ccp_version()`, and `ccp_enqueue_cmd()`. Engine structures include `ccp_aes_engine`, `ccp_xts_aes_engine`, `ccp_sha_engine`, `ccp_des3_engine`, `ccp_rsa_engine`, `ccp_passthru_engine`, `ccp_passthru_nomap_engine`, and `ccp_ecc_engine`. `struct ccp_cmd` selects an engine, carries flags, engine-specific union data, and a completion callback.

## Control Flow
When `CONFIG_CRYPTO_DEV_SP_CCP` is enabled, callers populate a `ccp_cmd` and enqueue it asynchronously. Queueing can return `-EINPROGRESS` or backlog with `-EBUSY` when permitted. Without CCP support, stubs return `-ENODEV` or version zero.

## Dependencies
Includes scatterlist, workqueue, list, and crypto algorithm headers.

## Integration Points
Used by kernel crypto drivers and consumers that offload operations to AMD CCP hardware.

## Risks
Each engine has required fields that are not enforced by type system. Scatterlist lengths, IV in/out mutation, DMA mapping flags, and backlog callback semantics must be handled exactly.

## Test/Build Signals
Tests should cover each engine mode, callback errors, backlog behavior, no-device stubs, DMA no-map passthrough, IV updates, and hardware engine error reporting.
