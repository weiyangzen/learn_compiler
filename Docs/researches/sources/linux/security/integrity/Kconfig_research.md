# Research: sources/linux/security/integrity/Kconfig

## Purpose
This Kconfig file defines the top-level integrity subsystem switches and shared keyring/signature options used by IMA, EVM, and platform certificate loading.

## Important APIs/data structures
- `CONFIG_INTEGRITY` enables the integrity subsystem when `CONFIG_SECURITY` is present.
- `CONFIG_INTEGRITY_SIGNATURE` enables multi-keyring digital signature verification and selects `KEYS` and `SIGNATURE`.
- `CONFIG_INTEGRITY_ASYMMETRIC_KEYS` enables asymmetric-key verification support and selects public-key, crypto, RSA, and X.509 parser support.
- `CONFIG_INTEGRITY_TRUSTED_KEYRING`, `CONFIG_INTEGRITY_PLATFORM_KEYRING`, and `CONFIG_INTEGRITY_MACHINE_KEYRING` control trust roots and keyring availability.
- `CONFIG_INTEGRITY_AUDIT` adds the `integrity_audit` kernel parameter and audit verbosity.

## Control flow
The file gates all integrity options under `if INTEGRITY`, defines shared primitives first, then sources `security/integrity/ima/Kconfig` and `security/integrity/evm/Kconfig`. Several hidden load options default on when platform support is available, such as `LOAD_UEFI_KEYS`, `LOAD_IPL_KEYS`, and `LOAD_PPC_KEYS`.

## Dependencies
The options depend on security, audit, system trusted/blacklist keyrings, secondary trusted keyrings, EFI, S390, PPC secure boot, and asymmetric crypto facilities. Selecting asymmetric keys pulls in cryptographic and certificate parsing dependencies.

## Integration points
The chosen symbols drive `security/integrity/Makefile`, keyring creation in `digsig.c`, platform certificate loaders, IMA appraisal behavior, and EVM signature support. Machine/platform keyring options affect where firmware or owner keys are trusted.

## Risks
Changing keyring trust options alters which certificates can validate integrity signatures. Machine keyring CA restriction options can silently route non-CA MOK keys to the platform keyring instead of `.machine`. Changing these options can break existing signed IMA/EVM deployments.

## Test/build signals
Kconfig dependency resolution is the primary build signal. A valid configuration should select required crypto/key subsystems automatically, build IMA/EVM subdirectories according to their own Kconfig files, and expose integrity audit behavior only with `CONFIG_AUDIT`.
