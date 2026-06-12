# Research: sources/linux/drivers/crypto/bcm/spu2.c

## Purpose
`spu2.c` implements the SPU2-specific backend for Broadcom crypto hardware. It translates the generic request model from `spu.h` into SPU2 FMD/OMD metadata, handles SPU2-specific algorithm encoding and request layout rules, and exposes the same high-level services as `spu.c` for a newer wire format.

## Important APIs/data structures
- Translation helpers `spu2_cipher_mode_xlate()`, `spu2_cipher_xlate()`, `spu2_hash_mode_xlate()`, and `spu2_hash_xlate()` map generic enums onto SPU2-specific enum values.
- Debug dump helpers `spu2_dump_fmd_ctrl0()`, `spu2_dump_fmd_ctrl1()`, `spu2_dump_fmd_ctrl2()`, `spu2_dump_fmd_ctrl3()`, `spu2_dump_fmd()`, `spu2_dump_omd()`, and `spu2_dump_msg_hdr()` decode request headers.
- FMD construction helpers `spu2_fmd_init()`, `spu2_fmd_ctrl0_write()`, `spu2_fmd_ctrl1_write()`, `spu2_fmd_ctrl2_write()`, and `spu2_fmd_ctrl3_write()` isolate fixed metadata word layout.
- Public backend APIs mirror SPU-M: `spu2_ctx_max_payload()`, `spu2_payload_length()`, `spu2_response_hdr_len()`, `spu2_hash_pad_len()`, `spu2_gcm_ccm_pad_len()`, `spu2_assoc_resp_len()`, `spu2_aead_ivlen()`, `spu2_hash_type()`, `spu2_digest_size()`, `spu2_create_request()`, `spu2_cipher_req_init()`, `spu2_cipher_req_finish()`, `spu2_request_pad()`, `spu2_status_process()`, `spu2_ccm_update_iv()`, and `spu2_wordalign_padlen()`.
- Central data structure is `struct SPU2_FMD`, with OMD bytes appended after it.

## Control flow
The file begins by converting software enums into SPU2 values. That translation step is mandatory because SPU2 bit encodings differ from SPU-M and unsupported modes such as RC4 are rejected early with `-EINVAL`.

`spu2_create_request()` is the main request path. It derives payload and cipher offsets from the generic parameter structs, adjusts `auth_first` for AES-GCM and AES-CCM according to SPU2 semantics, then translates cipher and hash selections. It contains an important special path for RFC4543 or zero-payload GCM: because SPU2 cannot run GCM cipher mode with a zero-length payload, the code converts the operation into a hash-only setup, moves the cipher key into hash-key storage, and repacks the payload/AAD layout. Once parameters are normalized, the function writes FMD ctrl0-ctrl3, appends OMD key and IV bytes, and returns the header length.

For skcipher requests, `spu2_cipher_req_init()` builds reusable FMD/OMD state at setkey time, while `spu2_cipher_req_finish()` toggles encrypt/decrypt in ctrl0, inserts the request IV into OMD, and writes the payload length into ctrl3. Padding and sizing helpers are simpler than SPU-M because SPU2 hardware performs hash and GCM/CCM padding internally; several helpers therefore return zero or “full hash” constants rather than computing software padding.

On completion, callers use `spu2_status_process()` to decode the default 2-byte little-endian status field, and `spu2_ccm_update_iv()` to strip CCM formatting bytes that SPU2 expects to be absent from the input IV.

## Dependencies
- Internal headers `util.h`, `spu.h`, and `spu2.h`.
- Kernel helpers from `<linux/kernel.h>`, `<linux/string.h>`, and `<linux/string_choices.h>`.
- Logging and shared sizing logic from `util.h` and `spu.h`.

## Integration points
- Implements the SPU2 half of the generic Broadcom SPU API exposed in `spu.h`.
- Consumes SPU2 bit definitions and enums from `spu2.h`.
- Shares debug infrastructure with `util.c`.
- Relies on the surrounding Broadcom crypto driver to select SPU2 versus SPU-M and to provide correctly prepared request parameter structs.

## Risks
- `spu2_create_request()` mutates caller-owned parameter structs in some cases, notably `req_opts->auth_first`, `hash_parms->key_len`, and `cipher_parms->key_len` in the GCM/RFC4543 fallback path. That makes call ordering and object reuse delicate.
- SPU2-specific assumptions differ materially from SPU-M: zero software padding, full-hash-only behavior, OMD-based IV placement, and a 2-byte status word. Mixing helper usage across backends would break requests.
- The code depends on exact ctrl-word field placement; incorrect shifts or lengths would produce syntactically valid but semantically wrong hardware metadata.
- `spu2_cipher_req_finish()` ORs payload length into ctrl3 rather than rewriting the field from scratch, which is safe only if `spu2_fmd_init()` left it clear and callers do not reuse a header without resetting it.

## Test/build signals
- Rich debug dump support makes runtime validation of generated FMD/OMD possible when debug logging is enabled.
- The file returns `-EINVAL` for unsupported translations, so integration tests can distinguish “bad generic request mapping” from transport failures.
- Several helpers intentionally return constants (`0`, `HASH_TYPE_FULL`, infinite payload) to reflect SPU2 hardware behavior; tests should confirm those assumptions against real hardware paths.
