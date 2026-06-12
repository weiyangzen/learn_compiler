# Research: sources/linux/certs/Kconfig

## Purpose
Defines Kconfig options for kernel certificate handling, trusted/secondary/blacklist keyrings, revocation lists, module signing keys, and optional ML-DSA module-signing support.

## Important APIs/Data Structures
- Configuration symbols such as `MODULE_SIG_KEY`, `SYSTEM_TRUSTED_KEYRING`, `SYSTEM_TRUSTED_KEYS`, `SECONDARY_TRUSTED_KEYRING`, `SYSTEM_BLACKLIST_KEYRING`, `SYSTEM_REVOCATION_LIST`, and `SYSTEM_BLACKLIST_AUTH_UPDATE`.
- Choice block for generated module-signing key type: RSA, ECDSA, ML-DSA-44/65/87.
- Capability probe symbol `OPENSSL_SUPPORTS_ML_DSA`.

## Control Flow
This file contributes no runtime code, but it drives compile-time feature selection. It gates whether certificate objects are built, whether additional keyrings are created, whether revocation lists are loaded, and whether user-space may update blacklist entries with PKCS#7-authenticated payloads. The module-signing key choice influences both Makefile behavior and the runtime trust model because the generated or supplied signing certificate is injected into the system certificate list.

## Dependencies
- Depends heavily on key-management, asymmetric-crypto, X.509 parsing, PKCS#7 parsing, module-signing, integrity, and OpenSSL capability probes.
- Help text points to admin-guide documentation and external tooling.

## Integration Points
- Controls compilation of `system_keyring.c`, `blacklist.c`, `system_certificates.S`, and `revocation_certificates.S`.
- Feeds variables used by `certs/Makefile`, especially for automatic key generation and certificate extraction.
- Shapes runtime verification policy by enabling or disabling keyrings and trust restrictions.

## Risks
- Misconfiguration can silently weaken or disable expected trust infrastructure, especially around secondary keyrings and revocation support.
- The OpenSSL feature probe for ML-DSA introduces host-toolchain dependence into configuration validity.
- Some help text encodes operational assumptions, such as recommended companion settings for machine-keyring linkage.

## Test/Build Signals
- Primary signals are Kconfig visibility and dependency resolution.
- Build matrices should include module-signing key generation paths, PKCS#11 URIs, trusted-keyring-only builds, blacklist-enabled builds, and ML-DSA-capable host environments.
