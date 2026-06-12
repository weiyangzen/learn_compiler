# Research: sources/linux/crypto/dh_helper.c

## Purpose
`dh_helper.c` defines the packed secret encoding used to move Diffie-Hellman parameters and private keys through the kernel KPP interface.

## Important APIs and Data Structures
The public APIs are `crypto_dh_key_len()`, `crypto_dh_encode_key()`, and `crypto_dh_decode_key()`. There is also an internal-but-exported decode helper, `__crypto_dh_decode_key()`, that skips some semantic validation.

The file uses `struct kpp_secret` as a fixed header and `struct dh` as the decoded view.

## Control Flow
`crypto_dh_key_len()` computes the exact buffer size required for the packed representation: `struct kpp_secret`, three integer lengths, then `key || p || g`.

`crypto_dh_encode_key()` serializes that layout into a caller-provided buffer. It writes the KPP header with `type = CRYPTO_KPP_SECRET_TYPE_DH`, then key length fields, then the raw byte strings. Any size mismatch results in `-EINVAL`.

`__crypto_dh_decode_key()` parses the same layout, verifies the type tag and total encoded length, and then points `params->key`, `params->p`, and `params->g` directly into the input buffer without allocating memory.

`crypto_dh_decode_key()` adds policy checks on top of the raw decode: `key_size` and `g_size` must not exceed `p_size`, and `p` must not be all zeros.

## Dependencies
The file depends on the generic KPP secret header definitions and on callers respecting the packed layout exactly.

## Integration Points
`dh.c` uses these helpers when accepting KPP secrets from callers and when the safe-prime templates need to synthesize a full DH secret blob for the underlying child tfm.

Any other in-kernel KPP user that wants to configure DH via the standard secret interface uses this format.

## Risks
Decoded pointers alias the original input buffer. Callers must preserve the buffer lifetime for as long as they read from the decoded `struct dh`.

`__crypto_dh_decode_key()` intentionally omits the stronger semantic checks in `crypto_dh_decode_key()`. Code choosing the internal helper must add its own validation or accept looser input.

The format is fixed-width for the length fields, so producer and consumer must agree on kernel ABI details like integer sizes within the same in-kernel environment.

## Test/Build Signals
The file’s primary signals are the three exported GPL symbols.

Round-trip encode/decode with matching length calculations and rejection of malformed lengths, wrong type tags, oversize `key/g`, and zero-valued `p` are the relevant runtime checks.
