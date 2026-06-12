# Research: sources/linux/security/integrity/ima/ima_mok.c

## Purpose
This file allocates the IMA blacklist keyring used to reject revoked IMA keys or signatures.

## Important APIs/data structures
- Global `ima_blacklist_keyring` points to the `.ima_blacklist` keyring.
- `ima_mok_init()` allocates the keyring during `device_initcall`.
- A `key_restriction` uses `restrict_link_by_builtin_trusted`.

## Control flow
Initialization allocates a restriction object, assigns the builtin trusted restriction check, then allocates `.ima_blacklist` with root ownership, view/read/write/search permissions, not-in-quota allocation, and keep flag. Allocation failures panic because blacklist infrastructure is considered required when configured.

## Dependencies
The file depends on Linux keyrings, system keyring restriction helpers, credentials, slab allocation, and initcall ordering.

## Integration points
`digsig_asymmetric.c` consults `get_ima_blacklist_keyring()` before normal asymmetric key lookup; keys found there cause signature verification rejection. IMA appraisal can also check blacklisted binary hashes.

## Risks
Panic on allocation failure is intentional but severe. Restricting links by builtin trust means blacklist updates depend on trusted certificates. The keyring must be allocated before verification paths need it.

## Test/build signals
Build inclusion is controlled by `CONFIG_IMA_BLACKLIST_KEYRING`. Runtime signals include the allocation notice and rejection of keys present in `.ima_blacklist`.
