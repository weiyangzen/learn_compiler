# Research: sources/linux/security/ipe/fs.h
## Purpose
This header exposes the IPE policy securityfs root and per-policy node management APIs.

## Important APIs/Data Structures
- `policy_root` points to `securityfs/ipe/policies` after initialization.
- `ipe_new_policyfs_node()` creates a policy directory and files.
- `ipe_del_policyfs_node()` removes a policy directory.

## Control Flow
No executable control flow is present.

## Dependencies
It depends on `policy.h` for `struct ipe_policy`.

## Integration Points
Top-level securityfs initialization sets `policy_root`. Policy allocation/freeing and update paths call the node helpers.

## Risks
Callers must only create policy nodes after `policy_root` exists. Removing active or referenced policy nodes must be synchronized by policyfs/policy code.

## Test/Build Signals
Build coverage validates declarations. Runtime signals include policy directories appearing/disappearing as policies are loaded, updated, and deleted.
