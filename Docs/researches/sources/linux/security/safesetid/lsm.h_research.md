# Research: sources/linux/security/safesetid/lsm.h

## Purpose
This header defines SafeSetID policy types, rule structures, global ruleset pointers, and the securityfs initialization entry point shared by the enforcement and policy-loading files.

## Important APIs/Data Structures
- `enum sid_policy_type` represents default, constrained, and explicitly allowed decisions.
- `kid_t` is a UID/GID union for shared policy code.
- `enum setid_type` distinguishes UID and GID policies.
- `struct setid_rule` stores source and destination IDs plus rule type.
- `struct setid_ruleset` contains the hash table, original policy string, RCU head, and policy type.
- `SETID_HASH_BITS` defines 256 hash buckets.

## Control Flow
The header has no executable control flow. It declares `_setid_policy_lookup()` for both enforcement and validation code and exposes the RCU ruleset pointers.

## Dependencies
It depends on kernel UID/GID types, hash table support, RCU callback storage, and Linux integer types.

## Integration Points
`lsm.c` uses the structures for enforcement. `securityfs.c` allocates, verifies, swaps, and releases `setid_ruleset` instances through the shared declarations.

## Risks
The `kid_t` union requires callers to use the correct `setid_type`; mixing UID and GID fields would produce incorrect policy decisions. Hash size affects lookup cost for large policies.

## Test/Build Signals
Compilation validates shared structure use between `lsm.c` and `securityfs.c`. Policy tests should exercise both UID and GID paths because they share structures but use different union fields and hash keys.
