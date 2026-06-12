# Research: sources/linux/security/selinux/ss/avtab.h

## Purpose

This header defines the SELinux access vector table structures and API. The avtab represents type enforcement access vectors, audit masks, transition/change/member type rules, and extended permissions indexed by source type, target type, and target class.

## Important APIs/Data Structures

- `struct avtab_key` stores source type, target type, target class, and a `specified` mask.
- Specifier flags include `AVTAB_ALLOWED`, `AVTAB_AUDITALLOW`, `AVTAB_AUDITDENY`, `AVTAB_TRANSITION`, `AVTAB_MEMBER`, `AVTAB_CHANGE`, and `AVTAB_XPERMS_*`.
- `struct avtab_extended_perms` stores xperm flavor, driver byte, and 256 permission bits.
- `struct avtab_datum` stores either a scalar data value or xperm pointer.
- `struct avtab_node` and `struct avtab` define the chained hash table.
- Public APIs cover init/allocation/destruction, policy read/write, insertion, and node search.

## Control Flow

Callers initialize an `avtab`, allocate buckets based on expected rule count, insert parsed rules, and search by a key whose `specified` mask selects the requested rule kind. Conditional policy code uses `AVTAB_ENABLED` and nonunique insertion to keep multiple candidate rules and enable/disable them at evaluation time.

## Dependencies

The header depends on `security.h` for extended permission data and policy/SID types. It forward-declares `policydb` and `policy_file` for parser/writer APIs.

## Integration Points

It is consumed by `policydb`, `services`, and conditional-policy code. The avtab is one of the core data structures used by SELinux access decision computation.

## Risks

`AVTAB_ENABLED_OLD` is wider than the `u16 specified` field but remains as compatibility metadata for old conditional avtab parsing; code must use the modern `AVTAB_ENABLED` bit in in-memory keys. Callers must distinguish scalar and xperm datums using `specified`; reading the wrong union arm would corrupt decisions.

## Test/Build Signals

Build signals include all avtab users agreeing on the flag layout and `MAX_AVTAB_HASH_BUCKETS`. Runtime/policy-load signals include successful parsing, duplicate-rule behavior, conditional enable toggling, and extended permission checks.
