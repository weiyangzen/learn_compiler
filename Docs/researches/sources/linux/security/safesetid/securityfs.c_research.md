# Research: sources/linux/security/safesetid/securityfs.c

## Purpose
This file implements the SafeSetID securityfs policy interface. It parses UID/GID allowlist text, builds replacement rulesets, verifies transitive safety, and atomically swaps active policies under RCU.

## Important APIs/Data Structures
- `uid_policy_update_lock` and `gid_policy_update_lock` serialize policy updates and reads.
- `parse_policy_line()` parses `<ID>:<ID>` lines in the writer's user namespace.
- `verify_ruleset()` detects destinations that would become unconstrained and adds self-rules as a fixup while returning `-EINVAL`.
- `handle_policy_update()` builds and installs a complete UID or GID ruleset.
- `safesetid_uid_file_fops` and `safesetid_gid_file_fops` expose read/write operations.

## Control Flow
Policy writes require `CAP_MAC_ADMIN` in `init_user_ns` and offset zero. The update path duplicates the user buffer, requires every policy line to end in newline, parses each rule, rejects duplicates, inserts into the hash table, verifies the result, then swaps the active RCU pointer under the relevant mutex. Reads take the same mutex, dereference the active policy safely, and return the stored original policy string. Initialization creates `/sys/kernel/security/safesetid/uid_allowlist_policy` and `gid_allowlist_policy`.

## Dependencies
The file depends on securityfs, credentials and namespaces, RCU pointer replacement, hash table helpers, and shared SafeSetID structures from `lsm.h`.

## Integration Points
`lsm.c` calls `safesetid_init_securityfs()` as the LSM's fs initcall. Enforcement hooks read the active policies via the global RCU ruleset pointers populated here.

## Risks
Parsing is strict: missing final newlines, invalid IDs, duplicate rules, or unsupported policy types fail writes. The verification path may install a fixed-up policy while returning `-EINVAL`, which callers must interpret carefully. RCU release must remain paired with policy replacement to avoid use-after-free.

## Test/Build Signals
Tests should cover successful UID/GID policy writes and reads, capability denial, nonzero offset writes, malformed lines, invalid namespace IDs, duplicate entries, transitive-unconstrained fixups, policy replacement, and concurrent enforcement lookups during update.
