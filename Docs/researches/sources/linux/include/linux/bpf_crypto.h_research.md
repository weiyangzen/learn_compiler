# Research: sources/linux/include/linux/bpf_crypto.h

## Purpose
This header defines the pluggable crypto provider interface used by BPF crypto helpers. It lets kernel crypto backends register a small vtable of transform allocation, keying, AEAD parameters, encrypt/decrypt, sizing, flags, and module ownership.

## Important APIs and Data Structures
- `struct bpf_crypto_type` contains provider callbacks: `alloc_tfm()`, `free_tfm()`, `has_algo()`, `setkey()`, `setauthsize()`, `encrypt()`, `decrypt()`, `ivsize()`, `statesize()`, and `get_flags()`.
- The provider also carries `struct module *owner` for module lifetime and a short `name[14]`.
- `bpf_crypto_register_type()` registers a provider; `bpf_crypto_unregister_type()` removes it.

## Control Flow
A provider fills `struct bpf_crypto_type` and registers it. BPF crypto helper implementation can select a provider by name/algorithm support, allocate a transform, set keys and authentication size, then invoke encrypt/decrypt with source, destination, length, and IV buffers. Unregistration removes the provider when it is no longer available.

## Dependencies
The header depends on standard kernel scalar types (`u8`, `u32`) and module ownership types through surrounding includes in implementation users. It has no configuration guard here, so callers must provide any feature gating elsewhere.

## Integration Points
It integrates BPF helper code with kernel crypto implementations and module reference management. The provider abstraction allows multiple crypto types without baking implementation details into BPF core declarations.

## Risks
Callback contracts must agree on buffer lengths, IV size, authentication size, and transform lifetime. The fixed provider name length can truncate careless names. Module ownership must be held correctly while transforms or callbacks are in use. Crypto operations may have sleeping or allocation constraints that helper call sites must respect.

## Test/Build Signals
Signals include provider registration/unregistration tests, algorithm discovery failures, setkey/setauthsize validation, encrypt/decrypt known-answer tests through BPF helpers, module unload tests, and builds with providers compiled in or modular.
