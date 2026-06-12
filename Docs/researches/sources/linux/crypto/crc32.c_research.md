# Research: sources/linux/crypto/crc32.c

## Purpose
Wraps the kernel’s `crc32_le` helper as a Crypto API `shash` algorithm named `crc32`, with optional seeding through `setkey()`.

## Important APIs/Data Structures
- `crc32_cra_init()`: initializes default seed to `0`.
- `crc32_setkey()`: accepts a 4-byte little-endian seed.
- `crc32_init()`, `update()`, `final()`, `finup()`, `digest()`.
- Single `struct shash_alg alg`.

## Control Flow
The tfm context stores the configured initial seed. Each request copies that seed into its descriptor context during `init()`, then `update()` accumulates CRC state using `crc32_le()`. `final()` writes the running CRC directly in little-endian order with no final XOR. One-shot `digest()` and `finup()` use the same semantics by calling `__crc32_finup()`.

## Dependencies
- Kernel `linux/crc32.h` implementation.
- Crypto API `shash` registration.

## Integration Points
- Exposes algorithm name `crc32` and driver name `crc32-lib`.
- Optional `setkey()` lets callers match protocols with nonzero starting accumulators.

## Risks
- The semantics intentionally omit the common final `^ 0xFFFFFFFF`; users expecting Ethernet-style CRC conventions need to manage that externally.
- Seed byte order is fixed as little-endian.

## Test/Build Signals
- Module alias `crc32`.
- No local self-test logic; registration success is the primary signal.
