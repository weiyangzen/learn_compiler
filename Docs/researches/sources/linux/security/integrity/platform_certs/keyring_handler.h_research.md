# Research: sources/linux/security/integrity/platform_certs/keyring_handler.h
## Purpose
This internal header declares EFI signature-list handler lookup functions and blacklist helpers for platform certificate loaders.

## Important APIs/Data Structures
- Declares handler lookup functions for db, MOK, CA keys, code-signing keys, and dbx.
- Declares blacklist helper entry points for X.509 TBS and binary hashes.
- Provides the `UEFI_QUIRK_SKIP_CERT` DMI initializer macro fallback.

## Control Flow
There is no executable control flow. The declarations let architecture-specific loaders share the same GUID-to-handler mapping.

## Dependencies
The header depends on EFI types and is included by the UEFI and powerpc loaders plus `keyring_handler.c`.

## Integration Points
Any new platform loader parsing EFI signature lists can include this header and reuse the existing handler mappings.

## Risks
Declaration mismatches break build coverage across platform loaders. The quirk macro encodes DMI matching shape used by the UEFI loader, so changes can affect firmware crash avoidance.

## Test/Build Signals
Successful builds of UEFI and powerpc certificate loaders validate the declarations. Runtime signals are correct DMI quirk matching and handler lookup behavior.
