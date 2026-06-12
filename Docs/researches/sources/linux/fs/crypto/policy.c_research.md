# Research: sources/linux/fs/crypto/policy.c

## Purpose
This file validates, converts, sets, gets, inherits, and displays fscrypt encryption policies. It bridges userspace policy ioctls, persistent per-inode fscrypt contexts, dummy encryption mount options, and policy compatibility checks between encrypted directories and children.

## Important APIs/Data Structures
- `fscrypt_policies_equal()` and `fscrypt_policy_to_key_spec()` compare policies and derive the master-key lookup spec.
- `fscrypt_supported_policy()` validates mode combinations, flags, reserved fields, data-unit sizes, stable-inode requirements, and casefold constraints.
- `fscrypt_policy_from_context()` converts on-disk context to in-memory policy.
- `fscrypt_ioctl_set_policy()`, `fscrypt_ioctl_get_policy()`, `fscrypt_ioctl_get_policy_ex()`, and `fscrypt_ioctl_get_nonce()` implement user-visible policy operations.
- `fscrypt_has_permitted_context()` enforces parent/child policy compatibility inside encrypted directory trees.
- `fscrypt_policy_to_inherit()`, `fscrypt_context_for_new_inode()`, and `fscrypt_set_context()` support new inode creation.
- `fscrypt_parse_test_dummy_encryption()`, `fscrypt_dummy_policies_equal()`, and `fscrypt_show_test_dummy_encryption()` implement dummy encryption mount option handling.

## Control Flow
Policy validation starts with version-specific allowed mode combinations. V1 accepts only legacy combinations and rejects casefolded directories. V2 accepts additional mode combinations, verifies mutually exclusive policy flags, validates optional sub-block data-unit sizes, checks DIRECT_KEY compatibility, and requires stable 32-bit inode numbers plus bounded file DUNs for IV_INO_LBLK modes.

Setting a policy copies the version-sized userspace structure, verifies ownership/capability and mount write access, locks the inode, then either sets a new policy on an empty directory or rejects attempts to change an existing different policy. V2 policy setting also verifies that the current user has added the referenced key identifier. Persistent contexts are created from policies by copying mode, flags, key spec, data-unit size, and a new random nonce.

Getting a policy prefers cached `fscrypt_inode_info` when present, otherwise reads the on-disk context. Parent/child permission checks allow unencrypted parents, reject unencrypted children inside encrypted directories, and compare policies after trying to set up encryption info. If both policies are unrecognized, access is allowed for deletion compatibility.

## Dependencies
The file depends on fscrypt private helpers, random nonce generation, mount write accounting, inode ownership checks, filesystem encryption callbacks (`get_context`, `set_context`, `empty_dir`, `get_dummy_policy`, stable-inode checks), usercopy, seq files, and superblock capability flags.

## Integration Points
Filesystem ioctl handlers call the exported policy functions. New inode creation uses `fscrypt_policy_to_inherit()`, `fscrypt_context_for_new_inode()`, and `fscrypt_set_context()` alongside `fscrypt_prepare_new_inode()` from keysetup. Operation hooks call `fscrypt_has_permitted_context()`. Keyring integration appears in v2 policy verification and dummy key identifier generation.

## Risks
Policy validation mistakes can create files that future kernels or hardware cannot safely decrypt. IV_INO_LBLK policies depend on stable inode numbers and bounded DUN ranges; accepting them on unsupported filesystems would break encryption tweak uniqueness. Changing policies on non-empty or already-encrypted directories would violate tree consistency. The legacy get-policy ioctl only supports v1, while the extended ioctl must correctly report required buffer sizes.

## Test/Build Signals
Runtime signals include setting v1/v2 policies, rejecting invalid mode pairs and flags, rejecting policy changes, enforcing empty-directory requirements, v2 key-added verification, IV_INO_LBLK filesystem capability checks, sub-block data-unit validation, nonce retrieval, parent/child context permission checks, dummy encryption option parsing/display, and compatibility of old and extended policy ioctls.
