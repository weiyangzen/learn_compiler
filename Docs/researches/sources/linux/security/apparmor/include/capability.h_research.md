# Research: sources/linux/security/apparmor/include/capability.h

## Purpose
This header declares the AppArmor capability mediation interface. It describes how a profile constrains Linux capabilities in addition to the kernel's ordinary capability logic.

## Important APIs/data structures
`struct aa_caps` stores six capability masks: `allow`, `audit`, `denied`, `quiet`, `kill`, and `extended`. These masks let a profile allow a capability, explicitly deny it, force or suppress logging, kill on selected requests, or mark capabilities for finer-grained mediation. `aa_sfs_entry_caps[]` exposes capability feature information through apparmorfs. `aa_profile_capget()` returns the capability set visible for a profile, and `aa_capable()` performs a capability access decision for a label.

## Control flow
The header itself is declarative. In the intended flow, LSM capability hooks obtain the current or target AppArmor label, skip work for unconfined labels, and call `aa_capable()` or intersect capability sets using `aa_profile_capget()`. The `aa_free_cap_rules()` inline is currently a no-op because the capability rule structure owns no dynamic allocations.

## Dependencies
It includes Linux scheduler capability-related context and `apparmorfs.h` for securityfs feature entries. It forward-declares `aa_label` and relies on `aa_profile` from policy definitions.

## Integration points
`lsm.c` uses this interface in `apparmor_capget()` and `apparmor_capable()`. `policy.h` embeds `struct aa_caps` inside `struct aa_ruleset`, placing capability rules next to file, policy, rlimit, and secmark rules.

## Risks
Capability mediation is mask-based, so bit definitions must track kernel capability numbering. A stale or inconsistent `extended` mask could route checks away from expected generic handling. Because cleanup is a no-op, adding dynamic members to `aa_caps` would require updating `aa_free_cap_rules()`.

## Test/build signals
Compilation of `lsm.c` capability hooks verifies the public prototypes. Runtime signals include `capget` results being reduced by profile `allow` masks and `capable` decisions generating audits according to audit/quiet/kill masks.
