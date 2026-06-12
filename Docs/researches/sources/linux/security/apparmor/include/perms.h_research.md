# Research: sources/linux/security/apparmor/include/perms.h

## Purpose
This header defines AppArmor permission bits, permission-set structure, accumulation logic, label cross-check macros, and audit/check APIs used by all mediation classes.

## Important APIs/data structures
Permission bits extend Linux `MAY_*` masks with create, delete, open, rename, setattr/getattr, credential, chmod/chown/chgrp, lock, mmap, mprotect, link, snapshot, stack, onexec, change-profile, and change-hat bits. `struct aa_perms` stores allow/deny, subtree, conditional, kill, complain, prompt, audit, quiet, hide, xindex, tag, and label fields. `PERMS_CHRS_MASK` and `PERMS_NAMES_MASK` split compact character auditing from named permissions.

## Control flow
Permission computation starts from policy match results and accumulates with `aa_perms_accum()` or `aa_perms_accum_raw()`. `aa_apply_modes_to_perms()` applies profile/audit modes. `aa_check_perms()` compares requested bits against allow/deny and chooses success, denial, complain-allowed, kill, quiet, or hide behavior. Cross-check macros evaluate both sides of label interactions.

## Dependencies
It includes Linux fs permission bits and AppArmor `label.h`. It references `aa_profile`, `aa_ruleset`, `aa_policydb`, `apparmor_audit_data`, and audit buffers.

## Integration points
`lib.c` implements auditing and final permission checks. File, network, IPC, task, mount, and io_uring mediation feed class-specific permission results into this shared structure. `policy.h` stores permission tables in `aa_policydb`.

## Risks
Permission bits are reused across classes, so a mask must be interpreted in class context. Accumulation rules distinguish overlapping denies, subtree constraints, audit/quiet, and complain/prompt behavior; using the raw accumulator incorrectly can overgrant or underaudit. `xindex`, tag, and label indexes must align with policy string tables.

## Test/build signals
Runtime signals include correct audit masks and names, complain-mode allows, hide-mode `-ENOENT`, kill-mode audit types, and cross-label permission decisions for ptrace, signal, Unix sockets, and label mediation.
