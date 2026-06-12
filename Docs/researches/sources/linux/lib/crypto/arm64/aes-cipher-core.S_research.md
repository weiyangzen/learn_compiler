# Research: sources/linux/lib/crypto/arm64/aes-cipher-core.S

## Purpose

This file implements a non-Crypto-Extension arm64 AES single-block cipher core. It provides scalar/table-based fallback encryption and decryption for systems or contexts where AES SIMD instructions cannot be used.

## Important APIs/Data Structures

The exported symbols are `__aes_arm64_encrypt()` and `__aes_arm64_decrypt()`. The code uses expanded AES round keys, T-tables from the local assembly data, and core integer registers for state words and table lookups.

## Control Flow

Each function enters a shared macro body that loads a 16-byte block, xors the first round key, runs repeated table-based rounds for the configured round count, then applies the final round and stores the output. Encrypt and decrypt differ by the table set and round macro selected.

## Dependencies

It includes `<linux/linkage.h>`, `<asm/assembler.h>`, and `<asm/cache.h>`. It depends on the generic AES expanded-key format produced by the arm64 key setup code.

## Integration Points

`sources/linux/lib/crypto/arm64/aes.h` calls these functions when AES Crypto Extensions are unavailable or `may_use_simd()` is false, making this the always-available arm64 fallback for `aes_encrypt_arch()` and `aes_decrypt_arch()`.

## Risks

Table-based AES can have cache-timing concerns depending on usage context. Correctness depends on table layout, endian conversions, and matching the decryption key schedule format.

## Test and Build Signals

Signals include successful arm64 assembly, AES known-answer tests across 128/192/256-bit keys, parity with CE and generic implementations, and coverage of fallback paths where SIMD use is intentionally disabled.
