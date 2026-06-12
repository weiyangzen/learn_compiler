# Research: sources/linux/drivers/nvme/common/Kconfig

## Purpose
`common/Kconfig` defines shared NVMe support options for keyring and authentication code plus KUnit tests for authentication helpers.

## Important APIs/Data Structures
- `NVME_KEYRING` is a tristate selecting `KEYS`.
- `NVME_AUTH` is a tristate selecting crypto dependencies for DH-HMAC-CHAP and TLS PSK derivation.
- `NVME_AUTH_KUNIT_TEST` builds authentication KUnit tests when KUnit and NVMe auth are enabled.

## Control Flow
There is no runtime control flow. Kconfig dependency resolution selects crypto and keyring infrastructure needed by the common objects.

## Dependencies
Options select `CRYPTO`, `CRYPTO_DH`, RFC7919 DH groups, SHA-256/SHA-512 crypto libraries, and `KEYS`; tests depend on `KUNIT && NVME_AUTH`.

## Integration Points
Host and target NVMe Kconfigs select `NVME_AUTH` and `NVME_KEYRING` when their authentication or TLS features require shared helpers.

## Risks
The options are mostly internal tristates, so incorrect selects can produce link failures when host/target objects call common exports without enabling the matching module.

## Test/Build Signals
Signals include Kconfig dependency checks, allmodconfig, host authentication builds, TLS-keyring builds, and running the `nvme-auth` KUnit suite.
