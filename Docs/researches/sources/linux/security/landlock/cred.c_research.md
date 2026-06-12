# Research: sources/linux/security/landlock/cred.c

## Purpose
Registers Landlock credential hooks and manages propagation and release of per-credential Landlock domains.

## Important APIs and Data Structures
- `hook_cred_prepare()` and `hook_cred_transfer()` copy Landlock credential state to new credentials and increment the domain refcount.
- `hook_cred_free()` defers domain release through `landlock_put_ruleset_deferred()`.
- With audit enabled, `hook_bprm_creds_for_exec()` resets `domain_exec` for each exec.
- `landlock_hooks[]` registers `cred_prepare`, `cred_transfer`, `cred_free`, and optionally `bprm_creds_for_exec`.

## Control Flow
When credentials are prepared or transferred, the old credential's Landlock blob is copied and the domain is held. When credentials are freed, the domain reference is dropped through a workqueue-safe deferred path. During exec, audit execution-state tracking is reset on the new credentials.

## Dependencies
Depends on LSM hook registration, `struct cred` security blobs, ruleset refcounting, and audit fields from `cred.h`.

## Integration Points
Called from `setup.c` through `landlock_add_cred_hooks()`. The credential domain is consumed by filesystem, network, task, and audit enforcement.

## Risks
Incorrect refcount balancing would leak or prematurely free immutable domains. Deferred release is needed because credential freeing may occur in contexts where direct ruleset freeing can sleep.

## Test/Build Signals
Builds with `CONFIG_SECURITY_LANDLOCK`. Runtime signals include inherited restrictions across fork/exec, released domains after task exit, and audit `domain_exec` reset after exec.
