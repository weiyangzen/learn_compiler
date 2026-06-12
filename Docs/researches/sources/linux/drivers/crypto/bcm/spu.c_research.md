# Research: sources/linux/drivers/crypto/bcm/spu.c

## Purpose
`spu.c` implements the Broadcom SPU-M message-format backend behind the hardware-agnostic interfaces declared in `spu.h`. Its main job is to translate generic cipher/hash/AEAD request parameters into SPU-M request headers, compute padding and response sizing rules that SPU-M requires, and decode status words and debug views of message headers.

## Important APIs/data structures
- `spum_dump_msg_hdr()` decodes a SPU-M request/response header for debug logging, walking `struct SPUHEADER`, `struct SCTX`, `struct BDESC_HEADER`, and `struct BD_HEADER`.
- `spum_ns2_ctx_max_payload()` and `spum_nsp_ctx_max_payload()` expose hardware payload ceilings for different SPU-M integrations, with XTS-specific reduction for the tweak carried in payload.
- `spum_payload_length()` and `spum_response_hdr_len()` let higher layers parse response framing.
- `spum_hash_pad_len()`, `spum_gcm_ccm_pad_len()`, `spum_assoc_resp_len()`, `spum_aead_ivlen()`, `spum_digest_size()`, and `spum_wordalign_padlen()` encode SPU-M-specific sizing rules.
- `spum_create_request()` is the central formatter for mixed cipher/hash/AEAD requests.
- `spum_cipher_req_init()` and `spum_cipher_req_finish()` split block-cipher header setup into setkey-time and request-time phases.
- `spum_request_pad()`, `spum_status_process()`, and `spum_ccm_update_iv()` handle payload tail construction, error decoding, and CCM IV rewriting.
- Global lookup tables `hash_alg_name[]` and `aead_alg_name[]` back debugfs/reporting in `util.c`.

## Control flow
The typical request-building path starts when higher layers compute generic parameters in `struct spu_request_opts`, `struct spu_cipher_parms`, `struct spu_hash_parms`, and `struct spu_aead_parms`, then call `spum_create_request()`. That function derives auth/cipher lengths and offsets, adjusts them for inbound AEAD and AES-XCBC quirks, emits `SPUHEADER` and `SCTX` words in big-endian form, appends optional auth key, cipher key, and IV material, handles RFC4543 special-casing by moving data into the authenticated region, then writes `BDESC` and `BD` offsets that define how the payload is interpreted.

For pure skcipher use, `spum_cipher_req_init()` prebuilds the static header and key area at setkey time, while `spum_cipher_req_finish()` updates request-specific direction, IV bytes, and data lengths. XTS is special: the tweak is forced out of IV storage and expected in payload, so finish-time logic zeroes the IV buffer and extends BD/BDESC lengths by `SPU_XTS_TWEAK_SIZE`.

On the receive side, callers can use `spum_payload_length()` and `spum_response_hdr_len()` to frame the response, then `spum_status_process()` to translate SPU-M status bits into `0`, `SPU_INVALID_ICV`, or `-EBADMSG`. CCM handling is split: `spum_ccm_update_iv()` rewrites the B0 control byte and plaintext length field before submission, while `spum_request_pad()` creates GCM/CCM alignment padding, hash padding, and 32-bit status alignment padding in the payload tail.

## Dependencies
- Internal Broadcom headers: `util.h`, `spu.h`, `spum.h`, and `cipher.h`.
- Kernel byte-order and memory helpers from `<linux/kernel.h>` and `<linux/string.h>`.
- SHA digest-size constants from `spu.h` includes (`<crypto/sha1.h>`, `<crypto/sha2.h>`).
- Debug logging macros from `util.h`, especially `flow_log`, `flow_dump`, and `packet_dump`.

## Integration points
- Serves as the SPU-M implementation of the generic SPU API that higher Broadcom crypto driver layers call through `spu.h`.
- Uses shared enums and parameter structs from `spu.h`, so callers can stay hardware-neutral and select SPU-M or SPU2 at runtime.
- Supplies names and framing helpers consumed by `util.c` debugfs reporting.
- Its request headers depend on wire-format structures and bit definitions in `spum.h`.

## Risks
- The code is tightly coupled to SPU-M byte ordering and field packing; offset or endian mistakes would corrupt hardware descriptors silently.
- Several behaviors are encoded as hardware workarounds rather than generic rules, notably avoiding `HASH_TYPE_FULL`, RFC4543 layout overrides, CCM ICV alignment, and XTS tweak placement. These are easy regression points if shared logic is refactored.
- `spum_create_request()` mutates lengths based on request mode combinations, so mismatched caller assumptions around `digestsize`, `assoc_size`, or `prebuf_len` can desynchronize payload contents from descriptor metadata.
- `spum_ccm_update_iv()` logs and returns on invalid IV length instead of hard-failing the caller, so upstream code must ensure validation happened earlier.

## Test/build signals
- The file exports a full set of non-static `spum_*` helpers with no local self-test; correctness is signaled primarily by successful integration with the Broadcom crypto driver path and by runtime behavior.
- Debug support is substantial: `spum_dump_msg_hdr()` and `packet_dump()` can validate constructed headers at runtime when `DEBUG` logging is enabled.
- Build-time coupling is strong: if `spu.h`/`spum.h` field definitions drift, this file will still compile but may misprogram hardware, so integration testing matters more than unit coverage.
