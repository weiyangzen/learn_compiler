# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-main.h

## Purpose
- Defines the core EIP93 driver-wide flags, ring sizes, device structures, and algorithm template wrapper used across all EIP93 implementation files.
- Establishes the shared vocabulary for algorithm capability bits, cipher/hash mode tests, and descriptor classification.

## Important APIs/Data Structures
- Macro families such as `EIP93_ALG_*`, `EIP93_HASH_*`, `EIP93_MODE_*`, and `EIP93_DESC_*` encode algorithm selection, direction, and descriptor-type metadata.
- Predicate helpers like `IS_AES()`, `IS_HMAC()`, `IS_RFC3686()`, and `IS_DECRYPT()` are used pervasively across the implementation to derive control flow from packed flags.
- `struct eip93_device` holds the MMIO base, device pointer, IRQ, and the active `struct eip93_ring`.
- `struct eip93_desc_ring` and `struct eip93_ring` define the coherent command/result ring state plus locks, tasklet, and async-request IDR.
- `struct eip93_alg_template` wraps Crypto API algorithm objects together with EIP93-specific flags and a bound device pointer.

## Control Flow
- This header does not execute code, but its constants drive nearly every branch in the EIP93 stack: algorithm registration checks, SA formatting, IV handling, request validation, and result dispatch all decode these flags.
- The ring structs model the request lifecycle from descriptor submission in `eip93-common.c` to IRQ/tasklet-driven completion in `eip93-main.c`.

## Dependencies
- Includes Crypto API internal headers for embedded `aead_alg`, `skcipher_alg`, and `ahash_alg` objects, plus bitfield and IRQ support.
- Serves as a prerequisite for nearly every other EIP93 header and source file.

## Integration Points
- Provides the unifying data structures that let algorithm frontends, common transport code, and the platform driver share state without circular source dependencies.
- The `struct eip93_alg_template` wrapper is the mechanism used by `eip93-main.c` to register heterogeneous Crypto API object types from one global array.

## Risks
- Global macros encode multiple semantic dimensions into one `u32 flags` field; adding new flags without careful mask maintenance could break predicate logic across many files.
- `EIP93_RING_NUM`, `EIP93_RING_BUSY`, and `EIP93_CRA_PRIORITY` are fixed compile-time constants, so scalability and prioritization are not runtime-tunable.

## Test/Build Signals
- Strong build signal: almost every EIP93 source file includes this header, so type or macro drift here would cause broad compile failures.
- Runtime signals are indirect but pervasive, because wrong flag definitions would change registered algorithms, SA setup, or result dispatch behavior across the whole driver.
