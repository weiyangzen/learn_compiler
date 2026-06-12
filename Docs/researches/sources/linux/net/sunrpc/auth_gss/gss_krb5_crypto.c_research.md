# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_crypto.c

## Purpose
`gss_krb5_crypto.c` implements Kerberos 5 cryptographic helpers used by RPCSEC_GSS wrap tokens: confounder generation, HMAC/checksum computation over XDR buffers, CBC/CTS encryption and decryption across segmented `xdr_buf`s, AES-SHA1/Camellia encrypt-then-checksum style operations, and RFC 8009 encrypt-then-MAC operations.

## Important APIs and Data Structures
- `krb5_make_confounder()` fills per-message random confounders.
- `krb5_encrypt()` is a simple block-aligned skcipher encrypt helper with optional IV.
- `gss_krb5_checksum()` computes a keyed digest over an XDR body and optional token header.
- `struct encryptor_desc` and `struct decryptor_desc` carry scatterlist state while processing fragmented XDR buffers.
- `xdr_extend_head()` shifts the head iovec to insert token/confounder bytes.
- `krb5_cbc_cts_encrypt()` and `krb5_cbc_cts_decrypt()` handle CBC plus CTS over `xdr_buf` data.
- `gss_krb5_aes_encrypt()` / `gss_krb5_aes_decrypt()` implement checksum-after-plaintext semantics.
- `krb5_etm_checksum()`, `krb5_etm_encrypt()`, and `krb5_etm_decrypt()` implement RFC 8009 IV-plus-ciphertext HMAC semantics.

## Control Flow
Wrap encryption inserts a confounder after the token header, arranges tail storage for copied plaintext token header and checksum, computes or defers HMAC depending on enctype, then encrypts the confounder plus payload with CBC-CTS. Decryption builds an XDR subsegment excluding token header and checksum, verifies the correct HMAC order for the enctype, decrypts, and returns head/tail skip counts for token removal. CBC-CTS helpers split large data into CBC-processed full blocks and a final CTS segment, using scatterlists to traverse head, pages, and tail without assuming contiguous memory.

## Dependencies
This file depends on Linux crypto skcipher/ahash APIs, scatterlists, XDR buffer processing helpers, random bytes, page/highmem primitives, Kerberos constants and `struct krb5_ctx`, and KUnit visibility for selected helpers.

## Integration Points
`gss_krb5_mech.c` installs these functions in each supported enctype profile. `gss_krb5_wrap.c` calls the profile's encrypt/decrypt callbacks. `gss_krb5_test.c` directly tests CBC-CTS, `gss_krb5_checksum()`, and `krb5_etm_checksum()` through KUnit-visible exports.

## Risks
XDR buffer mutation is fragile: `xdr_extend_head()` assumes enough slack and uses `BUG_ON` for oversized shifts. Scatterlist fragment accounting assumes at most four fragments for the relevant regions. The encrypt path temporarily swaps plaintext page-cache pages into `buf->pages` for checksum calculation; ownership mistakes could corrupt cached data. HMAC comparisons must remain constant-time; decrypt uses `crypto_memneq()`. Error code translation between negative errno and GSS major status must remain consistent for callers.

## Test and Build Signals
KUnit RFC 3962, RFC 6803, RFC 8009, and encryption self-test suites validate encryption, checksum, and decrypt round trips for available enctypes. Build depends on the crypto algorithms named by the selected enctype configs. Runtime failures show up as GSS wrap/unwrap errors and RPC authentication failures.
