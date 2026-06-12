# Research: sources/linux/security/ipe/policy_fs.c
## Purpose
This file implements per-policy securityfs directories and files for reading policy metadata/content, activating a policy, updating a policy, and deleting a policy.

## Important APIs/Data Structures
- `struct ipefs_file` describes each file under a policy directory.
- Per-policy files are `pkcs7`, `policy`, `name`, `version`, `active`, `update`, and `delete`.
- `ipe_new_policyfs_node()` creates the directory and files, then stores the policy pointer in the directory inode.
- `ipe_del_policyfs_node()` removes a policy directory tree.

## Control Flow
Read handlers lock the policy directory inode shared and return current policy fields or `-ENOENT` if the policy is being deleted. `active` writes require true and activate the policy under inode lock. `update` copies a signed blob and calls `ipe_update_policy()`. `delete` requires true, refuses to delete the active policy under `ipe_policy_lock`, clears `i_private`, waits for RCU readers, and frees the policy.

## Dependencies
The file depends on securityfs, inode locking, capability checks, user-copy helpers, IPE policy lifecycle APIs, active policy RCU state, and audit helpers.

## Integration Points
Top-level `fs.c` calls `ipe_new_policyfs_node()` for new policies and existing active boot policy. `policy.c` calls `ipe_del_policyfs_node()` from free paths and swaps policyfs ownership during updates.

## Risks
Correct inode locking around `i_private` is essential to avoid reading deleted policies. Active policy deletion is blocked, but non-active policies still require RCU synchronization before free. Update accepts signed PKCS#7 blobs only through this interface.

## Test/Build Signals
Signals include all expected files under each policy directory, correct reads of text/name/version/pkcs7, activation requiring `1`, deletion refusing active policies, updates rejecting same/older versions or name mismatches, and audit records for update failures.
