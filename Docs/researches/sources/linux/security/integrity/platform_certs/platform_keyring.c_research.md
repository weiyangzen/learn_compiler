# Research: sources/linux/security/integrity/platform_certs/platform_keyring.c
## Purpose
This file initializes the integrity platform keyring and provides a helper to add platform/firmware certificates without chain validation during kernel initialization.

## Important APIs/Data Structures
- `platform_keyring_init()` initializes `INTEGRITY_KEYRING_PLATFORM` at device init time.
- `add_to_platform_keyring()` imports a certificate with restricted permissions suitable for platform trust material.

## Control Flow
The device initcall creates the keyring before late platform loaders run. Each certificate addition calls `integrity_load_cert()` and logs an informational message on failure.

## Dependencies
The file depends on integrity keyring initialization and certificate loading APIs from the integrity subsystem.

## Integration Points
UEFI, powerpc, s390 IPL, and MOK fallback paths call `add_to_platform_keyring()` to populate platform trust.

## Risks
Certificates are added without validating a trust chain because firmware is the trust source. If firmware input is wrong or compromised, the keyring reflects that trust decision. Failed imports are logged but not propagated to parser callers.

## Test/Build Signals
Signals include platform keyring initialization before certificate loaders and successful import/logging behavior under `CONFIG_INTEGRITY_PLATFORM_KEYRING`.
