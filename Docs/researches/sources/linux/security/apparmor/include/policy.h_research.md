# Research: sources/linux/security/apparmor/include/policy.h

## Purpose
This header defines AppArmor policy databases, rulesets, attachments, profile modes, profile structure, and policy-management APIs. It is the central data model for loaded AppArmor policy.

## Important APIs/data structures
`enum profile_mode` distinguishes enforce, complain, kill, unconfined, and user modes. `struct aa_policydb` combines a DFA, permission table, transition strings, tags, and per-class start states. `struct aa_ruleset` groups general policy, file policy, capabilities, rlimits, and secmark rules. `struct aa_attachment` describes profile attachment matching. `struct aa_profile` embeds a common `aa_policy`, parent and namespace links, mode/audit/path flags, attachment, rules, raw data/hash, apparmorfs dentries, free-form data, and its label.

## Control flow
Policy loading allocates policydbs and profiles, fills rule tables, attaches profiles to namespaces, and exposes them through apparmorfs. Runtime mediation resolves the active label to profiles, selects the ruleset, starts DFA matching at the relevant class, looks up permissions, applies modes, and audits/checks the result.

## Dependencies
It includes Linux capability, credential, kref, rhashtable, scheduler, slab, and socket headers plus AppArmor audit, capability, domain, file, lib, label, net, perms, and resource headers.

## Integration points
Nearly every requested source file depends on this header. `lsm.c` uses global profile mode and `nullpdb`, `ipc.c` uses profile rules for signal mediation, `lib.c` initializes/destroys common policy data, and `policy_ns.h` binds profiles into namespaces.

## Risks
The header sits in the middle of several include cycles, so changes can cause broad build fallout. Policydb accept indexes must remain in bounds of permission tables. Profile mode and audit-mode macros alter security behavior globally and per profile. Dynamic members such as raw data, hashes, dentries, secmarks, and string tables require careful cleanup.

## Test/build signals
Build signals are successful compilation of all AppArmor mediation classes. Runtime signals include profile load/replace/remove, policy attachment on exec, correct mode behavior, secmark and rlimit integration, and clean profile teardown without dangling apparmorfs dentries.
