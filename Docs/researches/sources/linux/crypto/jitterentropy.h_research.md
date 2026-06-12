# Research: sources/linux/crypto/jitterentropy.h

## Purpose
- Declares the narrow interface between the standalone jitterentropy engine and the kernel-specific wrapper/testing code.
- It defines which helper functions the standalone collector can call for allocation, timing, hashing, lifecycle, and optional raw-sample capture.

## Important APIs/Data Structures
- Declares the helper functions `jent_kvzalloc()`, `jent_kvzfree()`, `jent_zalloc()`, `jent_zfree()`, `jent_get_nstime()`, `jent_hash_time()`, and `jent_read_random_block()`.
- Also declares the collector lifecycle API `jent_entropy_init()`, `jent_read_entropy()`, `jent_entropy_collector_alloc()`, `jent_entropy_collector_free()`, and the optional testing hooks that become no-op inline stubs when `CONFIG_CRYPTO_JITTERENTROPY_TESTINTERFACE` is disabled.

## Control Flow
- The header contains no runtime logic other than the compile-time selection of real testing hooks versus stubbed inline no-ops.
- Its main control-flow effect is to make `jitterentropy.c` independent of direct kernel debugfs or crypto-RNG implementation details by routing all such interactions through declared callbacks.

## Dependencies
- Depends on forward declarations for `struct sha3_ctx` and `struct rand_data`, leaving the concrete definitions to the implementation files.
- The conditional testing declarations depend on `CONFIG_CRYPTO_JITTERENTROPY_TESTINTERFACE`, so callers must tolerate both real collection and silent no-op builds.

## Integration Points
- It is the contract binding `jitterentropy.c`, `jitterentropy-kcapi.c`, and `jitterentropy-testing.c` together.
- By keeping the interface small, it lets the standalone engine remain mostly kernel-agnostic while still plugging into kernel allocation, timing, and diagnostics infrastructure.

## Risks
- Any signature drift between this header and its implementations would break the collector across file boundaries immediately.
- The stubbed testing hooks mean callers cannot infer that sample capture is active purely from calling the functions; behavior depends on build configuration.

## Test/Build Signals
- Successful compilation and linkage of the three jitterentropy source files is the main signal that this interface remains consistent.
- There are no tests in the header itself.
