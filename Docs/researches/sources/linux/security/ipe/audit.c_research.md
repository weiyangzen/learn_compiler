# Research: sources/linux/security/ipe/audit.c
## Purpose
This file emits IPE audit records for access decisions, policy loads, policy activations, and enforcement-mode changes.

## Important APIs/Data Structures
- `ipe_audit_match()` logs evaluated operation, hook, enforcement state, task, file identity, matched rule/default, and action.
- `ipe_audit_policy_load()` logs policy load success/failure and a SHA-256 digest of the PKCS#7 blob.
- `ipe_audit_policy_activation()` logs old and new active policy identity and digest.
- `ipe_audit_enforce()` logs enforcement state transitions.
- Name tables map IPE operations, hooks, and properties to audit strings.

## Control Flow
Access auditing skips successful allows unless `success_audit` is enabled. Denies always produce access records. Policy load/activation functions format policy metadata, hash `p->pkcs7`, and include audit login/session context. Enforcement changes are audited before the runtime flag is updated.

## Dependencies
The file depends on Linux audit APIs, SHA-256, current task metadata, IPE evaluation context, policy structures, hooks, and digest audit helpers.

## Integration Points
`eval.c` calls `ipe_audit_match()` for every policy decision. `policy.c`, `fs.c`, and `policy_fs.c` call policy load/activation/enforcement audit helpers.

## Risks
`audit_policy()` hashes `p->pkcs7`; unsigned policies have `pkcs7 == NULL` and `pkcs7len == 0`, so callers must ensure this is acceptable for the SHA-256 helper. Audit string approximations must stay in sync with parser tokens and enum ordering. Over-auditing successful events can be high volume.

## Test/Build Signals
Signals include deny audit records, optional allow records when `success_audit=1`, policy load records for success and error pointers, activation records with old/new policy metadata, and enforcement transition records.
