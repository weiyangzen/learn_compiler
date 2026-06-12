# Research: sources/linux/crypto/crc32c.c

## Purpose
Exports CRC-32C (Castagnoli) as a Crypto API `shash` algorithm with optional custom initial seed support.

## Important APIs/Data Structures
- `struct chksum_ctx` and `struct chksum_desc_ctx`.
- `crc32c_cra_init()`: initializes the default seed to `~0`.
- `chksum_setkey()`, `init()`, `update()`, `final()`, `finup()`, `digest()`.
- Single `struct shash_alg alg`.

## Control Flow
Like `crc32.c`, the tfm context stores the configured starting CRC. Request init copies that into the descriptor state. `update()` feeds bytes into `crc32c()`. `final()` and `finup()` apply a bitwise complement before writing the little-endian result, matching the CRC-32C convention used by the kernel helper wrapper here. One-shot digest uses the same behavior.

## Dependencies
- Kernel `crc32c()` helper from `linux/crc32.h`.
- Crypto API `shash` infrastructure.

## Integration Points
- Public algorithm name `crc32c`, driver `crc32c-lib`.
- Optional seeding allows protocol-specific accumulator behavior.

## Risks
- Behavior differs from `crc32.c`: default seed and final complement are both different, so consumers must not treat the two wrappers as interchangeable.
- Seed parsing is little-endian and strictly 4 bytes.

## Test/Build Signals
- Module alias `crc32c`.
- No embedded tests; activation is successful shash registration.
