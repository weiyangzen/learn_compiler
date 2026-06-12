# Research: sources/linux/security/keys/trusted-keys/Kconfig

## Purpose
Defines selectable trusted-key hardware or firmware backends and the aggregate `HAVE_TRUSTED_KEYS` capability. These choices decide which provider objects are compiled into the trusted key type.

## Important APIs and Data Structures
- `HAVE_TRUSTED_KEYS` is selected by any available backend.
- `TRUSTED_KEYS_TPM`, `TRUSTED_KEYS_TEE`, `TRUSTED_KEYS_CAAM`, `TRUSTED_KEYS_DCP`, and `TRUSTED_KEYS_PKWM` gate provider files.
- Dependencies bind each backend to its substrate: TPM, TEE, CAAM job ring/blob generation, NXP DCP, or PowerVM PLPKS.

## Control Flow
Kconfig evaluates backend dependencies relative to `TRUSTED_KEYS`. Enabled backends select `HAVE_TRUSTED_KEYS`; if none are enabled, the menu emits a "No trust source selected!" comment.

## Dependencies
Depends on Kconfig symbols from TPM, TEE, crypto, CAAM, DCP, and PowerPC pSeries PLPKS subsystems. TPM additionally selects hash, ASN.1, OID, and SHA helpers.

## Integration Points
The selected symbols drive `trusted-keys/Makefile` object inclusion and the provider table in `trusted_core.c`.

## Risks
Dependency expressions use `>= TRUSTED_KEYS`, so backend availability must track built-in/module relationships correctly. Missing a required `select` can produce link failures in provider code.

## Test/Build Signals
Configuration tests should verify that each backend can be enabled only with its substrate and that at least one backend selects `HAVE_TRUSTED_KEYS`. Build signals are the inclusion of matching `trusted_*.o` objects.
