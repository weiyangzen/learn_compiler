# Research: sources/linux/security/selinux/ss/policydb.h

## Purpose

`policydb.h` defines the core in-memory SELinux policy database contract. It names the policy datum types, object-context records, symbol/object table indexes, top-level `struct policydb`, binary `policy_file` cursor helpers, and public functions used by the security server.

## Important APIs/Data Structures

- Symbol datums: `perm_datum`, `common_datum`, `class_datum`, `role_datum`, `type_datum`, `user_datum`, `level_datum`, `cat_datum`, and `cond_bool_datum`.
- Transition/search records: `role_trans_key`, `role_trans_datum`, `filename_trans_key`, `filename_trans_datum`, `role_allow`, `range_trans`, and `type_set`.
- Labeling records: `ocontext` stores initial SID, port, interface, node, fs_use, IPv6, Infiniband PKey, and end-port contexts; `genfs` groups path-based filesystem labels.
- `struct policydb` holds all symbol tables, reverse indexes, TE and conditional avtabs, transition tables, object-context lists, policy capabilities, permissive/neveraudit maps, version flags, and key process class/permission values.
- Inline helpers `next_entry()` and `put_entry()` advance bounded binary-policy cursors; `sym_name()` maps value indexes back to policy names.

## Control Flow

This header is declarative, but it shapes policy load flow. Readers fill symbol tables and object-context lists, then indexing functions populate value-to-name and value-to-struct arrays. Runtime services use these arrays and hash tables to map external kernel classes to policy values, validate contexts, compute decisions, and serialize policy state back out.

## Dependencies

It includes `symtab.h`, `avtab.h`, `sidtab.h`, `ebitmap.h`, `mls_types.h`, `context.h`, and `constraint.h`. It also depends on SELinux constants such as `SELINUX_MAGIC`, policy version definitions, SID constants, and kernel allocation/overflow primitives used by inline cursor helpers.

## Integration Points

`policydb.c` owns construction/destruction and binary I/O. `services.c` embeds a `policydb` inside `struct selinux_policy` and uses it for access decisions, context conversion, booleans, object SID lookups, audit rules, NetLabel, and policy readback. `sidtab.c` relies on policy conversion arguments declared through `services.h` and policy context validity rules.

## Risks

Field layout and table constants are cross-file contracts; changing `SYM_NUM`, `OCON_NUM`, or datum semantics requires synchronized reader/writer and compatibility updates. `next_entry()` and `put_entry()` only protect buffer bounds, so callers must validate logical counts and lengths. Reverse-index arrays use value minus one indexing, making zero or out-of-range policy values dangerous.

## Test/Build Signals

Compilation should catch missing structure users across SELinux policy, MLS, conditionals, NetLabel, and XFRM code. Runtime signals include loading policies that exercise all symbol kinds, object-context kinds, capabilities, permissive maps, neveraudit maps, and successful conversion between policy names and numeric class/permission values.
