# Research: sources/linux/crypto/ecdsa-p1363.c

## Purpose
`ecdsa-p1363.c` provides a crypto template that wraps an underlying ECDSA verification algorithm and changes the expected signature encoding to IEEE P1363 raw concatenation (`r || s`).

## Important APIs and Data Structures
`struct ecdsa_p1363_ctx` stores the spawned child `crypto_sig`.

The main verification API is `ecdsa_p1363_verify()`. Template construction is handled by `ecdsa_p1363_create()`, and child lifecycle is managed by `ecdsa_p1363_init_tfm()` / `ecdsa_p1363_exit_tfm()`.

## Control Flow
At verify time, the wrapper queries the child key size, derives the byte length of one coordinate, requires the signature length to equal `2 * keylen`, converts the first half into `sig.r` and the second half into `sig.s` with `ecc_digits_from_bytes()`, and delegates to `crypto_sig_verify()` on the child.

At template-creation time, the file checks that the chosen child algorithm is of type `SIG` and that its `cra_name` begins with `"ecdsa"`. It then inherits priority, names the new instance with `crypto_inst_setname()`, installs wrapper callbacks, and registers the instance.

## Dependencies
The file depends on the `crypto_sig` template/spawn infrastructure and on ECC limb-conversion helpers to map byte strings into `struct ecdsa_raw_sig`.

## Integration Points
The template object `ecdsa_p1363_tmpl` is not self-registered here; `ecdsa.c` registers it during its module init. That makes this file an integration-sidecar to the main ECDSA module rather than a standalone module.

Consumers instantiate names like `p1363(ecdsa-nist-p256)` to get raw-signature verification over an existing ECDSA backend.

## Risks
The wrapper is verify-only and assumes the child exposes a stable `crypto_sig_keysize()` meaning in bits. Incorrect key-size interpretation would corrupt `r/s` parsing.

The template only checks the child name prefix, not deeper semantic compatibility. Any future nonstandard algorithm with an `ecdsa*` name but different raw-signature expectations would be miswrapped.

## Test/Build Signals
The file exposes `MODULE_ALIAS_CRYPTO("p1363")`, but runtime availability depends on `ecdsa.c` registering the template.

Useful signals are successful instantiation over a child ECDSA algorithm and correct accept/reject behavior for exact-length raw signatures.
