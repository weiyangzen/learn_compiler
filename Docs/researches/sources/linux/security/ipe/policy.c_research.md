# Research: sources/linux/security/ipe/policy.c
## Purpose
This file manages IPE policy object lifecycle, PKCS#7 verification, version comparisons, policy updates, and active-policy switching.

## Important APIs/Data Structures
- `ipe_policy_lock` serializes active policy writers.
- `ipe_new_policy()` allocates, verifies or duplicates policy text, and parses a policy.
- `ipe_update_policy()` replaces an existing policy with a newer same-name version and updates active policy if needed.
- `ipe_set_active_pol()` activates a loaded policy subject to version ordering.
- `ipe_free_policy()` tears down policyfs, parsed policy, text, and PKCS#7 storage.

## Control Flow
New policy creation accepts either plain text or a PKCS#7 blob. Signed policy blobs are verified against the secondary keyring and optionally platform keyring; the PKCS#7 callback points `new->text` at verified payload data. Updates parse a new policy, require name equality and strictly newer version, swap policyfs ownership, publish via RCU if replacing the active policy, synchronize, and free the old object. Activation refuses downgrades relative to the current active policy.

## Dependencies
The file depends on kernel signature verification, IPE parser, audit helpers, policyfs helpers, RCU, and mutex locking.

## Integration Points
Securityfs top-level and per-policy files call policy creation, update, activation, and free APIs. `eval.c` reads `ipe_active_policy`. `ipe.c` creates an initial boot policy through `ipe_new_policy()`.

## Risks
The text ownership model differs for signed and unsigned policies: signed text points inside `pkcs7`, while unsigned text is separately allocated. Version comparison compresses three `u16` fields into a `u64`; parser overflow checks must remain intact. RCU synchronization is required before freeing replaced active policies.

## Test/Build Signals
Signals include successful unsigned boot policy parsing, signed policy verification with configured keyrings, rejection of name mismatches and stale versions, active policy switch audit records, and no use-after-free under concurrent evaluation.
