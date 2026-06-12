# Research: sources/linux/crypto/Makefile

## Purpose
This Makefile maps crypto Kconfig selections to concrete object files and composite modules. It is the build-time wiring layer that assembles the crypto core, algorithm family frontends, concrete algorithms, and AF_ALG userspace adaptors from this directory.

## Important APIs / Data Structures
- `obj-$(CONFIG_...) += ...` binds configuration symbols to compilation units.
- Composite objects such as `crypto_algapi-y`, `crypto_hash-y`, `crypto_acompress-y`, `cryptomgr-y`, and `aegis128-y` define multi-object modules.
- Per-object flags like `CFLAGS_aegis128-neon-inner.o`, `CFLAGS_REMOVE_aegis128-neon-inner.o`, `CFLAGS_chacha.o`, and sanitizer overrides express file-specific compilation constraints.
- ASN.1 generated object dependencies for RSA/ECDSA/ECRDSA show how crypto code depends on generated parser artifacts.

## Control Flow
- The file starts by building the root `crypto.o` when `CONFIG_CRYPTO` is enabled.
- It then layers in type backends: `algapi.o`/`scatterwalk.o`, `aead.o`, `skcipher.o`, `ahash.o`, `akcipher.o`, and `acompress.o`.
- Template/test support is grouped into `cryptomgr.o` from `algboss.o` and `testmgr.o`.
- Concrete algorithms such as `adiantum.o`, `aes.o`, and `aegis128.o` are conditionally added later.
- AF_ALG support is split into a core transport object (`af_alg.o`) plus per-type adaptors (`algif_hash.o`, `algif_skcipher.o`, `algif_rng.o`, `algif_aead.o`).
- Architecture checks for `ARCH=arm` and `ARCH=arm64` add SIMD sources and special compiler flags for AEGIS-128.

## Dependencies
- Driven by symbols from `sources/linux/crypto/Kconfig`.
- Depends on generated ASN.1 headers/objects for public-key helpers.
- Uses compiler/architecture features for special handling of NEON/AES and sanitizer-sensitive code.
- Expects other directory-level make fragments such as `crypto/async_tx/`, `crypto/asymmetric_keys/`, and `crypto/krb5/`.

## Integration Points
- `obj-$(CONFIG_CRYPTO_ADIANTUM) += adiantum.o` integrates the Adiantum template implementation.
- `obj-$(CONFIG_CRYPTO_AEGIS128) += aegis128.o` plus `aegis128-y := aegis128-core.o` and optional NEON pieces matches the split runtime design in the AEGIS files.
- `obj-$(CONFIG_CRYPTO_USER_API) += af_alg.o` and the `CRYPTO_USER_API_*` lines connect the AF_ALG framework to its protocol-specific shims.
- `obj-$(CONFIG_CRYPTO_MANAGER2) += cryptomgr.o` connects build-time manager enablement to the notifier/test logic in `algboss.c`.

## Risks
- Architecture-specific flag handling is fragile: the AEGIS NEON inner object depends on exact compiler flags and on restoring/removing general-regs-only constraints.
- Composite object definitions rely on ordering; changing order can alter symbol resolution or init sequencing.
- Feature combinations can silently omit userspace adaptors or hash support if the matching `CONFIG_` symbol is absent.
- Special-case sanitizer and optimization overrides indicate code that is sensitive to toolchain behavior.

## Test / Build Signals
- Each `obj-$(CONFIG_...)` line is a direct build signal for the associated source.
- `CFLAGS_*` and sanitizer overrides are strong hints that those objects need specialized validation across toolchains.
- The conditional inclusion of `bpf_crypto_skcipher.o` when `CONFIG_BPF_SYSCALL=y` shows an extra integration point with BPF-enabled builds.
- The AEGIS SIMD branches are the clearest build signal that arm/arm64 support is intentionally divergent.
