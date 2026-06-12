# Research: sources/linux/lib/crypto/chacha.c

## Purpose

`chacha.c` provides the public ChaCha stream-cipher library entry points and dispatches between the generic block loop and optional architecture-optimized implementations.

## Important APIs and Data Structures

- `chacha_crypt()` XORs ChaCha keystream into `src` to produce `dst`.
- `hchacha_block()` exposes HChaCha through the same arch/generic dispatch layer.
- `chacha_crypt_generic()` is the portable block-loop implementation.
- `struct chacha_state` carries the initialized constants, key, counter, and nonce words.

## Control Flow

The generic encrypt/decrypt loop repeatedly calls `chacha_block_generic()` into a stack `stream` buffer, XORs whole 64-byte blocks with `crypto_xor_cpy()`, then handles a final partial block if needed. Public wrappers call `chacha_crypt_arch()` and `hchacha_block_arch()`, which are either defined by an included architecture header or mapped to the generic implementations.

## Dependencies

The file depends on `<crypto/chacha.h>`, `<crypto/utils.h>` for XOR helpers, module/export infrastructure, and optionally `$(SRCARCH)/chacha.h` under `CONFIG_CRYPTO_LIB_CHACHA_ARCH`.

## Integration Points

`chacha_crypt()` is the library surface used by AEAD and other ChaCha consumers. `hchacha_block()` feeds XChaCha setup in `chacha20poly1305.c`. Architecture files, including the MIPS header in this group, plug in through the same function names.

## Risks

The stack keystream buffer is not explicitly wiped in this file, so callers and architecture paths need to avoid exposing it; the block primitive does clear its internal copied state. Source and destination overlap is expected only in ways supported by the XOR helper. Round count validation occurs in the block implementation, not the public wrapper.

## Test and Build Signals

Build coverage should include both `CONFIG_CRYPTO_LIB_CHACHA_ARCH=n` and arch-enabled builds. Functional signals are ChaCha20/XChaCha consumers passing known-answer tests and correct results for partial lengths below 64 bytes.
