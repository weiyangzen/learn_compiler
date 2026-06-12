# Research: sources/linux/security/apparmor/capability.c

## Purpose

`capability.c` implements AppArmor mediation of Linux capability checks. It maps capability numbers to policy permissions, audits capability use, suppresses duplicate audit messages, and exposes allowed capabilities for a profile.

## Important APIs and Data Structures

- `capability_names.h` supplies generated capability-name strings and `AA_SFS_CAPS_MASK`.
- `aa_sfs_entry_caps[]` exposes capability feature metadata in securityfs.
- `struct audit_cache` is a per-CPU cache suppressing duplicate capability audit messages for the same subject credential/capability within one second.
- `profile_capable()` checks one confined profile using DFA-based capability rules or legacy `rules->caps` sets.
- `aa_capable()` iterates all confined profiles in a label for an LSM capability request.
- `aa_profile_capget()` returns the effective capability set for a profile.

## Control Flow

`aa_capable()` builds audit data and calls `profile_capable()` for each confined profile. Newer policy uses `RULE_MEDIATES(AA_CLASS_CAP)`, indexes capability permissions in 32-bit chunks, applies profile modes, and calls `aa_check_perms()`. Older policy checks `allow` and `denied` capability sets and audits through `audit_caps()`. `audit_caps()` selects audit, kill, quiet, or complain behavior and uses the per-CPU cache to avoid repeated messages.

## Dependencies

The file depends on Linux capability APIs, timekeeping, per-CPU variables, security capability option flags, AppArmor audit, policy rulesets, credential handling, and generated capability tables from the AppArmor Makefile.

## Integration Points

It is called from AppArmor LSM hooks for capability checks and contributes feature metadata to apparmorfs. `aa_profile_capget()` is used by AppArmor interfaces that need to report a profile's capability view.

## Risks

Capability indexing splits capabilities into 32-bit DFA chunks, so shifts and loop bounds must match `CAP_LAST_CAP`. Duplicate audit suppression stores credential references and must balance `get_cred()`/`put_cred()`. Optional no-audit checks still audit in complain mode, which is intentional but easy to misinterpret. The legacy fallback must remain compatible with older policy formats.

## Test and Build Signals

Signals include capability allow/deny behavior matching policy, audit records with correct `capname`, duplicate suppression under repeated denials, kill/quiet/complain behavior, and correct feature mask generation. Tests should cover both DFA-mediated and legacy capability rules.
