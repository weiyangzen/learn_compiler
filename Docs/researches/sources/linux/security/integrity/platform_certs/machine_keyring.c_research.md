# Research: sources/linux/security/integrity/platform_certs/machine_keyring.c
## Purpose
This file initializes the integrity machine keyring and provides policy for adding imputed-trust certificates such as MOK keys.

## Important APIs/Data Structures
- `machine_keyring_init()` initializes `INTEGRITY_KEYRING_MACHINE` at device init time.
- `add_to_machine_keyring()` loads a certificate into the machine keyring, falling back to the platform keyring on EFI systems if restrictions reject it.
- `imputed_trust_enabled()` decides whether firmware/MOK-imputed keys should be trusted by the machine keyring.

## Control Flow
Device init creates the keyring. Certificate additions use view-only user permissions plus all positive permissions except setattr, then call `integrity_load_cert()`. On UEFI, MOK trust is enabled only when `MokListTrustedRT` exists; the lookup is cached by `trust_moklist()`. Non-UEFI platforms enable imputed trust by default.

## Dependencies
The file depends on EFI helpers, MOK variable table lookup, and integrity keyring/certificate loading APIs.

## Integration Points
`keyring_handler.c` routes some MOK and CA key imports here. UEFI and powerpc loaders use the resulting handler behavior to populate `.machine` trust.

## Risks
Machine-keyring trust policy differs between UEFI and non-UEFI systems. Fallback to the platform keyring can preserve usability but changes the trust domain. Cached MOK trust state means later variable changes do not affect the current boot.

## Test/Build Signals
Signals include machine keyring initialization, MOK keys going to machine only when `MokListTrustedRT` is present, fallback to platform keyring on restriction failure when configured, and non-UEFI loaders treating imputed trust as enabled.
