# Research: sources/linux/security/safesetid/lsm.c

## Purpose
This file implements SafeSetID enforcement hooks. It gates UID/GID transitions and restricts non-setid uses of `CAP_SETUID` and `CAP_SETGID` for source IDs governed by SafeSetID policy.

## Important APIs/Data Structures
- `safesetid_setuid_rules` and `safesetid_setgid_rules` are RCU pointers to active rulesets.
- `_setid_policy_lookup()` scans a ruleset hash bucket and returns default, constrained, or allowed.
- `setid_policy_lookup()` selects the active UID or GID ruleset under RCU.
- `safesetid_security_hooks[]` registers `task_fix_setuid`, `task_fix_setgid`, `task_fix_setgroups`, and `capable`.

## Control Flow
Capability checks ignore unrelated capabilities and setid-in-progress checks. For constrained IDs, they deny CAP_SETUID/CAP_SETGID uses outside approved setid paths. The setuid/setgid hooks first skip unconstrained source IDs, then verify each new real/effective/saved/filesystem ID is either already present in old credentials or allowed by policy. Setgroups iterates supplementary groups similarly. Violations log warnings, send `SIGKILL`, and return `-EACCES`.

## Dependencies
The implementation depends on LSM hooks, credential structures, capability constants, RCU ruleset access, hash table policy helpers from `lsm.h`, and securityfs initialization from `securityfs.c`.

## Integration Points
The LSM registers through `DEFINE_LSM(safesetid_security_init)` and uses `initcall_fs = safesetid_init_securityfs` to create policy files after core security initialization.

## Risks
Policy lookup correctness is critical because constrained IDs lose broad CAP_SETUID/CAP_SETGID functionality. The code intentionally kills processes on blocked transitions to avoid partial privilege-drop hazards. RCU access must match policy replacement/freeing behavior in `securityfs.c`.

## Test/Build Signals
Tests should cover unconstrained IDs, allowed and disallowed UID/GID transitions, fsuid/fsgid changes, supplementary group changes, CAP_SETUID/CAP_SETGID side uses such as user namespace mappings, and policy replacement under concurrent lookups.
