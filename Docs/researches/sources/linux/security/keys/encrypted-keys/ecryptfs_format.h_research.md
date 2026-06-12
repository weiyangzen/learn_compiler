# Research: sources/linux/security/keys/encrypted-keys/ecryptfs_format.h
## Purpose
This header declares eCryptfs formatting helpers for encrypted keys and defines the local PGP digest identifier used by the helper implementation.

## Important APIs/Data Structures
- `PGP_DIGEST_ALGO_SHA512` is defined as `10` for eCryptfs token hash selection.
- Declares `ecryptfs_get_auth_tok_key()`, `ecryptfs_get_versions()`, and `ecryptfs_fill_auth_tok()`.

## Control Flow
No executable control flow is present.

## Dependencies
The header depends on `<linux/ecryptfs.h>` for `struct ecryptfs_auth_tok` and eCryptfs constants.

## Integration Points
`ecryptfs_format.c` implements these declarations; encrypted-key code includes the header to produce eCryptfs payloads.

## Risks
The digest constant and function prototypes must remain compatible with eCryptfs format expectations. Header guard naming must prevent duplicate inclusion across encrypted key code.

## Test/Build Signals
Builds of `CONFIG_ENCRYPTED_KEYS` validate the header. Runtime signals match the eCryptfs helper behavior described in the `.c` report.
