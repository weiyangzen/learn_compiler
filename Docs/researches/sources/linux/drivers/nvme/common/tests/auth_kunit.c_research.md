# Research: sources/linux/drivers/nvme/common/tests/auth_kunit.c

## Purpose
`auth_kunit.c` provides KUnit coverage for NVMe authentication TLS PSK derivation helpers.

## Important APIs/Data Structures
- `struct nvme_auth_test_values` stores hash ID, hash length, expected generated PSK, expected digest, and expected TLS PSK.
- Test helpers call `nvme_auth_generate_psk()`, `nvme_auth_generate_digest()`, and `nvme_auth_derive_tls_psk()`.
- KUnit cases cover SHA-256, SHA-384, and SHA-512 behavior.

## Control Flow
The shared test initializes deterministic session key and challenge buffers, generates a PSK, compares it to a fixed vector, generates the PSK digest, and either expects SHA-512 digest rejection or derives and validates the final TLS PSK. KUnit cleanup actions free allocated outputs.

## Dependencies
The tests depend on KUnit, crypto SHA digest-size constants, NVMe auth headers, slab allocation, and `CONFIG_NVME_AUTH`.

## Integration Points
The common Makefile builds this file under `CONFIG_NVME_AUTH_KUNIT_TEST`. It directly validates helper behavior in `common/auth.c`.

## Risks
The tests cover happy-path fixed vectors and SHA-512 rejection, but not malformed inputs, allocation failures, key CRC parsing, or DH KPP behavior. Expected vectors must be updated only when the spec-derived derivation changes.

## Test/Build Signals
Primary signal is the `nvme-auth` KUnit suite passing. Build signal is inclusion of `tests/auth_kunit.o` when the Kconfig option is enabled.
