# Research: sources/linux/include/keys/system_keyring.h

## Purpose
Declares system keyrings, trust restriction helpers, module certificate loading, blacklist checks, and platform/machine keyring setup.

## Important APIs/data structures
The public surface includes structures/forward declarations `key`, `key_type`, `pkcs7_message`; enums `blacklist_hash_type`; functions `restrict_link_by_builtin_trusted`, `restrict_link_by_digsig_builtin`, `load_module_cert`, `restrict_link_by_builtin_and_secondary_trusted`, `restrict_link_by_digsig_builtin_and_secondary`, `add_to_secondary_keyring`, `restrict_link_by_builtin_secondary_and_machine`, `set_machine_trusted_keys`, `mark_hash_blacklisted`, `is_hash_blacklisted`, `is_binary_blacklisted`, `add_key_to_revocation_list`; macros `restrict_link_by_builtin_trusted`, `restrict_link_by_digsig_builtin`, `restrict_link_by_builtin_and_secondary_trusted`, `restrict_link_by_digsig_builtin_and_secondary`, `restrict_link_by_builtin_secondary_and_machine`. These declarations are consumed by key-type implementations and security/integrity code.

## Control flow
The header itself has no executable flow. The expected flow is key preparse or lookup, payload allocation/association with `struct key`, optional restriction or verification checks, and cleanup through the declared type-specific helpers.

## Dependencies
Depends on `linux/key.h` plus key-management core types supplied by the kernel. Several declarations are intentionally forward-only to avoid pulling full parser or crypto implementations into every includer.

## Integration points
Integrated with the kernel key retention service through exported `key_type` objects, keyring restrictions, authentication helpers, trusted-key backend operation tables, or asymmetric/signature verification paths.

## Risks
These declarations sit on security-sensitive boundaries. Incorrect payload lifetime handling, mismatched parser ownership, stale restriction logic, or backend operation-table mismatches can cause use-after-free bugs or trust decisions that do not match policy.

## Test/build signals
Build signals include matching prototypes with key-type implementation files and no missing forward declarations. Runtime signals include successful key add/search/request operations, expected permission failures, valid signature or blacklist decisions, and backend-specific trusted-key seal/unseal success.
