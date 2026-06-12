# Research: sources/linux/arch/powerpc/crypto/Kconfig

## Purpose
Kconfig menu that exposes PowerPC accelerated crypto implementations and their architecture constraints. It belongs to the architecture-specific PowerPC crypto stack, where low-level code is selected only on matching CPUs and then registered into the kernel Crypto API. Its main output is configuration state rather than executable code.

## Important APIs/Data Structures
Important configuration symbols and relationships include `CRYPTO_AES_PPC_SPE`, `CRYPTO_AES_GCM_P10`, `CRYPTO_DEV_VMX`, `CRYPTO_DEV_VMX_ENCRYPT`, `CRYPTO_LIB_AES`, `CRYPTO_SKCIPHER`, `CRYPTO_ALGAPI`, `CRYPTO_AEAD`.

## Control Flow
Kconfig processes `CRYPTO_AES_PPC_SPE`, `CRYPTO_AES_GCM_P10`, `CRYPTO_DEV_VMX`, `CRYPTO_DEV_VMX_ENCRYPT`, `CRYPTO_LIB_AES` as menu entries, resolves `depends on` and `select` relationships, and only then exposes the matching accelerators to later Makefile stages.

## Dependencies
It also depends on Kconfig symbols outside the file to satisfy the declared architecture and CPU feature constraints.

## Integration Points
The menu entries here control whether the PowerPC crypto objects in the sibling Makefile are even eligible for compilation and module packaging.

## Risks
The main risk is correctness under low-level CPU-specific acceleration: wrong key scheduling, counter handling, SIMD state management, or fallback selection can produce silent data corruption or security regressions rather than obvious crashes. Even though the file may be declarative, a mismatch in constants, section layout, or build gating can break consumers far away from the declaration point.

## Test/Build Signals
The main build signal is whether the menu entries become selectable under the stated CPU and endianness constraints. Runtime confidence comes from algorithm registration, self-tests in the Crypto API stack, and successful encrypted/decrypted data paths on matching PowerPC hardware or emulation.
