# Research: sources/linux/security/ipe/fs.c
## Purpose
This file creates IPE's top-level securityfs interface for runtime enforcement/audit switches and new policy deployment.

## Important APIs/Data Structures
- `ipe_init_securityfs()` creates `securityfs/ipe` with `success_audit`, `enforce`, `policies`, and `new_policy` entries.
- `policy_root` is exported for per-policy subdirectories.
- File operations implement reads/writes for audit and enforce booleans plus new policy creation.

## Control Flow
At LSM fs init, the code creates the securityfs tree if IPE is enabled. Writes to `success_audit` and `enforce` require `CAP_MAC_ADMIN` in the init user namespace. `new_policy` copies a user-supplied PKCS#7 blob, creates a policy with `ipe_new_policy()`, then creates its per-policy securityfs node and audits load success or failure.

## Dependencies
The file depends on securityfs, capability checks, user-copy helpers, IPE policy creation, policyfs node creation, audit helpers, and evaluator globals.

## Integration Points
`ipe.c` references `ipe_init_securityfs()` through `DEFINE_LSM(... initcall_fs ...)`. `policy_fs.c` uses `policy_root` for per-policy directories.

## Risks
Securityfs creation is all-or-error; partial failures remove the root. Policy creation from `new_policy` expects signed PKCS#7 input because it calls `ipe_new_policy(NULL, 0, copy, len)`. Runtime toggles are global and require capability checks to remain strict.

## Test/Build Signals
Signals include presence of the securityfs tree when IPE is enabled, correct read/write of `success_audit` and `enforce`, audit on enforcement changes, rejection without `CAP_MAC_ADMIN`, and policy directory creation after writing `new_policy`.
