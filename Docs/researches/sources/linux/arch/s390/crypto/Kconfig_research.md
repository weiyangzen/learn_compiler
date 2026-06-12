# Research: sources/linux/arch/s390/crypto/Kconfig

## Purpose
This Kconfig file exposes the s390 accelerated crypto menu and the configuration symbols for the listed AES and HMAC drivers. It documents the hardware generation support expectations and makes the architecture-specific algorithms selectable through the normal kernel configuration flow.

## Important APIs/Data Structures
The important configuration interfaces are CRYPTO_AES_S390 and CRYPTO_HMAC_S390 under the menu titled Accelerated Cryptographic Algorithms for CPU (s390). Each symbol encodes dependencies or selections into the generic crypto framework, such as CRYPTO_SKCIPHER for AES modes and CRYPTO_HASH for HMAC.

## Control Flow
Control flow here is entirely configurational: enabling or disabling these tristate options determines whether the corresponding objects in arch/s390/crypto/Makefile are built. The help text also acts as policy documentation for which CPU generations provide acceleration for which modes.

## Dependencies
It depends on Kconfig infrastructure and the generic crypto symbols it selects. It also assumes the implementation objects and registration logic in aes_s390.c and hmac_s390.c remain aligned with the user-visible help text.

## Integration Points
The Makefile uses these symbols to include aes_s390.o and hmac_s390.o. This file only covers part of the implementation subset, so it should be read together with the Makefile when reviewing which s390 crypto objects are gated here versus elsewhere.

## Risks
A notable risk is drift between what the help text promises, what the Makefile builds, and what the runtime CPACF probes actually register. Because only a subset of s390 crypto objects is described here, reviewers can also mistakenly assume the whole directory is configured from this file alone.

## Test/Build Signals
The main signals are menu visibility in configuration tools and the presence or absence of the corresponding objects in the build. Runtime registration in the crypto API is the follow-on validation that the selected config and hardware capabilities agree.
