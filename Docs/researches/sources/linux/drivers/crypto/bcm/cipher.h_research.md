# Research: sources/linux/drivers/crypto/bcm/cipher.h

## Purpose
This header defines the shared constants, enums, request/context structures, and device-wide state used by the Broadcom SPU symmetric crypto driver. It is the type contract that lets `cipher.c` coordinate with mailbox transport code and the SPU/SPU2 protocol helpers in the rest of the Broadcom subtree.

## Important APIs/Data Structures
- Sizing/constants such as `MAX_KEY_SIZE`, `MAX_IV_SIZE`, `MAX_DIGEST_SIZE`, `HASH_CARRY_MAX`, `SPU_MSG_ALIGN`, and `SPU_MB_RETRY_MAX` set the envelope for request buffers and fallback logic.
- `enum op_type`, `enum spu_spu_type`, and `enum spu_spu_subtype` classify operation counters and hardware variants.
- `struct iproc_alg_s`: wraps one registered kernel crypto algorithm plus Broadcom-specific cipher/auth metadata and a `registered` flag for teardown.
- `struct spu_msg_buf`: preallocated request/response scratch space for SPU headers, IVs, digests, padding, status words, and mode-specific union members.
- `struct iproc_ctx_s`: per-transform context holding encryption/authentication keys, salt/IV state, digest size, algorithm metadata, max payload, fallback AEAD, prebuilt request-header template, and optional software hash descriptor.
- `struct spu_hash_export_s`: exported incremental-hash state that intentionally excludes heavyweight message buffers.
- `struct iproc_reqctx_s`: per-request runtime state, including request progress counters, scatterlist cursors, mailbox message, IV/carry buffers, message buffers, fallback AEAD subrequest storage, and request flags.
- `struct spu_hw`: large function-pointer table abstracting SPU-M vs SPU2 header creation, padding, status parsing, IV handling, payload sizing, and register bases.
- `struct bcm_device_private`: singleton driver-global state with the platform device, `spu_hw` instance, counters, mailbox channels, debugfs entries, and BCM header length.

## Control Flow
- There is no executable flow here, but the layout strongly shapes the implementation:
  - transform init in `cipher.c` fills `iproc_ctx_s` from `iproc_alg_s` and hardware callbacks in `spu_hw`;
  - request submission updates the scatterlist cursors and message buffers in `iproc_reqctx_s`;
  - mailbox completion and crypto statistics update the counters and mailbox fields in `bcm_device_private`.
- The function-pointer indirection in `spu_hw` is the main control-flow abstraction boundary, letting the implementation switch behavior per hardware family without duplicating the high-level request pipeline.

## Dependencies
- Linux crypto API headers for skcipher, ahash, aead, AES, ARC4, GCM, and SHA families.
- Mailbox framework types from `linux/mailbox/brcm-message.h` and `linux/mailbox_client.h`.
- Local Broadcom protocol headers `spu.h`, `spum.h`, and `spu2.h`.

## Integration Points
- Exported global `iproc_priv` gives all driver translation units access to shared device state.
- The type definitions mirror the expectations of both the crypto API and the Broadcom mailbox transport layer.
- `spu_hw` is the explicit integration seam between generic request handling in `cipher.c` and hardware-formatting helpers implemented elsewhere.

## Risks
- Buffer sizing is centralized here; a mismatch between these fixed maxima and hardware protocol growth would become a silent memory-layout bug across the whole driver.
- `bcm_device_private` is global singleton state, which simplifies the implementation but limits multi-instance flexibility and raises coupling across translation units.
- `iproc_reqctx_s` mixes state for skcipher, ahash, and AEAD requests in one large structure; future feature additions risk subtle field reuse mistakes.

## Test/Build Signals
- This header’s build signal is structural: all Broadcom crypto translation units must agree on these sizes, enums, and function signatures.
- Export/import support for hashes is signaled by `struct spu_hash_export_s` and `hash->statesize` consumers in the implementation.
- There are no tests in the header, but the shape of `spu_msg_buf` and `iproc_reqctx_s` reveals what the runtime paths expect to preserve across async request lifecycles.
