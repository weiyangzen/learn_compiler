# Research: sources/linux/crypto/bpf_crypto_skcipher.c

## Purpose
Bridges the Crypto API `lskcipher` interface into the BPF crypto type registry so BPF programs can discover and use symmetric-key cipher services through a stable `bpf_crypto_type` adapter.

## Important APIs/Data Structures
- Adapter functions: `bpf_crypto_lskcipher_alloc_tfm()`, `free_tfm()`, `has_algo()`, `setkey()`, `encrypt()`, `decrypt()`, `ivsize()`, `statesize()`, `get_flags()`.
- `static const struct bpf_crypto_type bpf_crypto_lskcipher_type`.

## Control Flow
This file is intentionally thin: every operation forwards directly to the corresponding `crypto_lskcipher_*` or `crypto_has_skcipher()` helper. Module init registers the `bpf_crypto_lskcipher_type` under the name `"skcipher"`. Module exit unregisters it and warns if unregistration fails.

## Dependencies
- BPF crypto core via `linux/bpf_crypto.h`.
- Crypto API `lskcipher` allocation and execution helpers.

## Integration Points
- Enables BPF-side consumers to allocate cipher transforms by algorithm name and query IV/state sizing.
- The `owner = THIS_MODULE` field ties lifetime management to this module.

## Risks
- The adapter adds almost no policy or validation beyond what the underlying Crypto API does, so misuse is surfaced late by lower layers.
- `has_algo()` checks `crypto_has_skcipher()` with `CRYPTO_ALG_TYPE_LSKCIPHER`; semantic drift between skcipher/lskcipher types would directly affect BPF visibility.

## Test/Build Signals
- Successful `bpf_crypto_register_type()` is the build/runtime activation signal.
- `WARN_ON_ONCE()` during unload provides the only local failure instrumentation.
