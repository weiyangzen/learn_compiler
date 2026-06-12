# Research: sources/linux/crypto/ecb.c

## Purpose
`ecb.c` implements the Electronic Codebook template for the Linux crypto API, supporting both native lskcipher children and a fallback path that wraps classic `crypto_cipher` implementations.

## Important APIs and Data Structures
`crypto_ecb_crypt()` is the common loop that applies a child block encrypt/decrypt function over full blocks and rejects leftover bytes at finalization time.

The fallback path uses `struct crypto_cipher *` stored in the lskcipher context and is wired through `crypto_ecb_encrypt2()`, `crypto_ecb_decrypt2()`, `lskcipher_setkey_simple2()`, `lskcipher_init_tfm_simple2()`, and `lskcipher_exit_tfm_simple2()`.

Template constructors are `crypto_ecb_create2()` for the fallback and `crypto_ecb_create()` for the preferred native-lskcipher path.

## Control Flow
`crypto_ecb_create()` first tries `lskcipher_alloc_instance_simple()`, which can wrap an existing lskcipher child directly. If that fails, it falls back to `crypto_ecb_create2()`, which allocates an instance around a classic block cipher spawn.

In either path, ECB enforces `ivsize = 0`. For native lskciphers it also rejects children that already require an IV.

At runtime, encrypt/decrypt calls repeatedly apply the child block transform across full blocks. If the request is marked final and there are leftover bytes, the file returns `-EINVAL`; otherwise it returns the number of pending bytes so the upper lskcipher layer can continue buffering/streaming.

## Dependencies
The file depends on internal cipher and lskcipher APIs, crypto spawn helpers, and template registration support.

## Integration Points
Any block cipher or block-oriented lskcipher can be wrapped as `ecb(...)` provided it does not require an IV. This makes ECB available uniformly regardless of whether the underlying implementation exposes the newer lskcipher interface or only the classic cipher API.

## Risks
ECB intentionally does no chaining or IV handling, so it is only appropriate when higher-level code explicitly wants independent block transforms.

Partial-block handling is strict on final requests. Callers that stream data must understand the `final` flag semantics or they will see `-EINVAL` for leftover bytes.

The fallback path stores only a `crypto_cipher *`, so future child algorithms that rely on richer lskcipher semantics cannot use that simplified wrapper.

## Test/Build Signals
The module registers a single `ecb` template and advertises `MODULE_ALIAS_CRYPTO("ecb")`.

Useful signals are successful instantiation over both native lskcipher and classic cipher children, rejection of IV-requiring children, and correct leftover-byte failure on final requests.
