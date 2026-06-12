# Research: sources/linux/crypto/rsa-pkcs1pad.c

## Purpose
Implements an RSA encryption/decryption wrapper that adds PKCS #1 v1.5 type-2 padding around a child RSA `akcipher` transform. It is meant for RSA encryption-style use cases rather than signatures and handles padding generation, stripping, and size normalization around the raw modular exponentiation backend.

## Important APIs/data structures
`struct pkcs1pad_ctx` stores the child RSA transform and cached modulus size, `struct pkcs1pad_inst_ctx` stores the spawn used during template instantiation, and `struct pkcs1pad_request` embeds temporary scatterlists, transient padding buffers, and a child `akcipher_request`. Main routines are `pkcs1pad_encrypt()`, `pkcs1pad_decrypt()`, their completion helpers, and the key setup wrappers `pkcs1pad_set_pub_key()` and `pkcs1pad_set_priv_key()`.

## Control flow
Key setup uses `rsa_set_key()` to configure the child and cache the modulus size. Encryption validates input length against the PKCS #1 minimum overhead, allocates a padding string buffer, fills it with nonzero random bytes, prefixes `0x02 || PS || 0x00`, chains that buffer ahead of the plaintext in a scatterlist, and calls the child encrypt operation. Completion left-pads the resulting integer to the full modulus width. Decryption runs the child private operation into a temporary buffer, tolerates an optional leading zero, checks for `0x02`, scans for the separator byte after at least eight bytes of padding, then returns the recovered message or an error.

## Dependencies
Depends on the internal `akcipher` template API, the internal RSA helper layer for `rsa_set_key()`, Linux random-number support for nonzero padding bytes, and scatterlist helpers for staging the encoded message.

## Integration points
The file wraps a raw RSA provider and presents a higher-level padded `akcipher` algorithm to Crypto API consumers. It is the encryption/decryption counterpart to `rsassa-pkcs1.c`, which handles signature-style EMSA encoding on top of RSA.

## Risks
PKCS #1 v1.5 padding is historically error-prone and side-channel sensitive. This code performs straightforward parsing and length checks, but any difference in error timing or reporting could matter to sensitive protocols. The wrapper also allocates and copies temporary buffers on both paths, so request sizing and cleanup correctness are important for both security and stability.

## Test/build signals
Build success requires the template and child RSA hooks to compile and register. Runtime validation is correct length reporting, successful round-trip encryption/decryption for legal messages, rejection of undersized padding or malformed separators, and preservation of modulus-width output formatting.
