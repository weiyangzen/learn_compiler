# Research: sources/linux/crypto/ecdsa-x962.c

## Purpose
`ecdsa-x962.c` provides a crypto template that wraps an underlying ECDSA verifier and accepts signatures encoded as ASN.1 `ECDSA-Sig-Value` (X9.62 / RFC 5480 style) instead of raw limb structs.

## Important APIs and Data Structures
`struct ecdsa_x962_ctx` stores the child verifier. `struct ecdsa_x962_signature_ctx` stores the decoded `struct ecdsa_raw_sig` plus the expected limb count.

`ecdsa_get_signature_r()` and `ecdsa_get_signature_s()` are ASN.1 decoder callbacks used by `ecdsasignature_decoder` from `ecdsasignature.asn1.h`.

The main verify entry point is `ecdsa_x962_verify()`. Size/introspection helpers are `ecdsa_x962_key_size()`, `ecdsa_x962_max_size()`, and `ecdsa_x962_digest_size()`.

## Control Flow
`ecdsa_x962_verify()` derives `ndigits` from the child key size, runs `asn1_ber_decoder()` over the supplied signature, fills `sig_ctx.sig.r` and `sig_ctx.sig.s` via the decoder callbacks, and then delegates to the child `crypto_sig_verify()`.

`ecdsa_get_signature_rs()` enforces the integer-size rules of ASN.1: one optional leading zero byte is accepted to force positive sign representation; anything larger or missing the required leading zero when oversized is rejected.

`ecdsa_x962_max_size()` estimates the maximum ASN.1 size based on the child key size and the fact that P-192/P-256/P-384 coordinates may need a leading zero while P-521 does not.

Template creation mirrors `ecdsa-p1363.c`: require a `SIG` child whose name starts with `"ecdsa"`, inherit metadata, and register a sig instance.

## Dependencies
The file depends on the kernel ASN.1 BER decoder, the generated `ecdsasignature_decoder`, sig template/spawn infrastructure, and ECC byte-to-limb helpers.

## Integration Points
Like the P1363 wrapper, this template is registered by `ecdsa.c` rather than by standalone module init in this file.

It is the adapter that lets higher-level key and certificate code feed RFC 5480/X.509-style ECDSA signatures into the kernel crypto `sig` API.

## Risks
ASN.1 decoding is length-sensitive and easy to get wrong. The wrapper’s accept/reject behavior depends on strict handling of optional leading zero bytes and on the generated ASN.1 decoder remaining compatible with the expected signature grammar.

`max_size()` is an estimate contract for callers. If the child key-size semantics or ASN.1 assumptions change, buffer sizing for users of the sig API could break.

## Test/Build Signals
The file exports `MODULE_ALIAS_CRYPTO("x962")`, with real runtime availability again depending on `ecdsa.c` registering the template.

Good signals are successful BER decode of valid ECDSA signatures, rejection of malformed ASN.1 integers, and correct delegation to the child verifier.
