# Research: sources/linux/lib/crypto/Kconfig

## Purpose
This Kconfig file declares the selectable symbols for Linux crypto library components and their architecture-specific acceleration switches. It controls which generic libraries, mode helpers, and per-architecture optimized back ends can be built.

## Important APIs/data structures
The central data structures are Kconfig symbols such as `CRYPTO_LIB_AES`, `CRYPTO_LIB_AES_ARCH`, `CRYPTO_LIB_AESCFB`, `CRYPTO_LIB_AESGCM`, `CRYPTO_LIB_CHACHA`, `CRYPTO_LIB_CURVE25519`, `CRYPTO_LIB_GF128HASH`, `CRYPTO_LIB_POLY1305`, `CRYPTO_LIB_SHA1`, and related `_ARCH` or `_GENERIC` symbols. The file uses `tristate`, `bool`, `depends on`, `select`, `default y if`, and help text to encode build policy.

## Control flow
Kconfig has declarative flow: selecting high-level libraries pulls required support libraries, while `_ARCH` booleans default to enabled on architectures with implemented back ends and required feature constraints. Some symbols, such as `CRYPTO_LIB_CURVE25519_GENERIC` and `CRYPTO_LIB_POLY1305_GENERIC`, are enabled when architecture code needs or lacks a generic fallback.

## Dependencies
The file depends on global architecture and toolchain symbols including `ARM`, `ARM64`, `X86_64`, `KERNEL_MODE_NEON`, `KMSAN`, `UML`, `TOOLCHAIN_HAS_VECTOR_CRYPTO`, `RISCV_EFFICIENT_VECTOR_UNALIGNED_ACCESS`, and CPU endianness or feature symbols.

## Integration points
`Makefile` consumes these symbols to build specific objects. C and assembly sources rely on these symbols for conditional compilation and runtime dispatch availability.

## Risks
Incorrect defaults can silently include unsupported assembly, omit required generic fallback code, or select SIMD code under instrumentation modes that cannot support it. `select` bypasses dependency checks, so it must be conservative.

## Test/build signals
Build matrix coverage across architectures is the key signal. Relevant configurations include generic-only builds, ARM with and without `KERNEL_MODE_NEON`, x86 accelerated builds, UML, KMSAN, and module versus built-in crypto libraries.
