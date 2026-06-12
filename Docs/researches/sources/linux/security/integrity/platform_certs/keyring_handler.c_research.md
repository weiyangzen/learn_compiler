# Research: sources/linux/security/integrity/platform_certs/keyring_handler.c
## Purpose
This file maps EFI signature-list GUIDs to concrete actions: add X.509 certificates to integrity keyrings or add hashes/certificates to revocation mechanisms.

## Important APIs/Data Structures
- `get_handler_for_db()` maps UEFI db X.509 certificates to the platform keyring.
- `get_handler_for_mok()` maps MOK X.509 certificates to machine or platform keyring depending on imputed trust.
- `get_handler_for_ca_keys()` maps CA keys to the machine keyring.
- `get_handler_for_code_signing_keys()` maps code-signing keys to the secondary keyring.
- `get_handler_for_dbx()` maps X.509 TBS hashes, binary hashes, and X.509 revocation certs to blacklist/revocation handlers.

## Control Flow
Each handler lookup compares the incoming EFI GUID against known X.509, X.509 SHA256, and SHA256 GUIDs. The returned element handler is later invoked by `parse_efi_signature_list()` for each signature element.

## Dependencies
The file depends on EFI GUID constants, asymmetric/system keyring APIs, blacklist helpers, revocation-list helpers, and integrity platform/machine keyring APIs.

## Integration Points
Platform loaders in this directory pass these lookup functions to `parse_efi_signature_list()` for each firmware variable type.

## Risks
Incorrect GUID mapping can place trust material in the wrong keyring or fail to blacklist revoked material. MOK routing depends on `imputed_trust_enabled()`, so UEFI variable behavior affects trust decisions.

## Test/Build Signals
Signals include db certificates entering the platform keyring, trusted CA keys entering machine keyring, module signing keys entering secondary keyring, dbx hashes reaching blacklist APIs, and MOK keys routing differently depending on machine-keyring trust configuration.
