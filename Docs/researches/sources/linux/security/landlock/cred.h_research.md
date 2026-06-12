# Research: sources/linux/security/landlock/cred.h

## Purpose
Defines the Landlock credential security blob and helpers to retrieve current or task domains and decide whether a domain applies to a requested access family.

## Important APIs and Data Structures
- `struct landlock_cred_security` stores the enforced `domain`; audit builds also store `domain_exec` and `log_subdomains_off`.
- `landlock_cred()` maps a kernel `cred` to the Landlock blob using `landlock_blob_sizes`.
- `landlock_cred_copy()` replaces destination domain state while refcounting correctly.
- `landlocked()` tests whether a task has a Landlock domain.
- `landlock_get_applicable_subject()` returns the Landlock subject only if at least one active layer handles requested masks.

## Control Flow
Access checks build `struct access_masks`, call `landlock_get_applicable_subject()`, and skip enforcement if no domain or no matching handled rights exist. The helper scans layers from youngest to oldest and can return the youngest handling layer.

## Dependencies
Depends on credential, RCU, ruleset, access, limits, and setup declarations.

## Integration Points
Used by all enforcement hooks. The blob size is registered in `setup.c`, populated in `cred.c`, and interpreted by audit and file-owner signal handling.

## Risks
`landlock_get_task_domain()` must be called under RCU for non-current tasks. `landlock_cred_copy()` overwrites packed state and must stay aligned with future fields. Layer scanning semantics affect which domain is logged for topology and scope denials.

## Test/Build Signals
Compile-time audit assertion verifies `domain_exec` can hold all layers. Runtime signals include enforcement skipping for unhandled access families and correct inheritance of domains across credential changes.
