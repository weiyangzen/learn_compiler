# Research: sources/linux/security/selinux/ss/policydb.c

## Purpose

`policydb.c` implements the SELinux binary policy database loader, serializer, index builder, validator, and destructor. It turns policy bytes into in-kernel symbol tables, access-vector tables, object-context lists, role/type/range transition tables, policy capabilities, and reverse lookup arrays used by the security services.

## Important APIs/Data Structures

- Public entry points: `policydb_read()`, `policydb_write()`, `policydb_destroy()`, `policydb_load_isids()`, `policydb_context_isvalid()`, `policydb_{class,role,type}_isvalid()`, `policydb_filenametr_search()`, `policydb_rangetr_search()`, `policydb_roletr_search()`, `str_read()`, `string_to_security_class()`, and `string_to_av_perm()`.
- `policydb_compat[]` maps policy versions to the number of symbol and object-context tables expected in the binary format.
- Reader/writer helper tables dispatch per-symbol parsing and serialization for commons, classes, roles, types, users, booleans, sensitivities, and categories.
- Hash key helpers cover filename transitions, range transitions, and role transitions.
- Index builders populate `sym_val_to_name[]`, `class_val_to_struct`, `role_val_to_struct`, `type_val_to_struct`, `user_val_to_struct`, and boolean indexes after reading.

## Control Flow

`policydb_read()` initializes an empty `policydb`, validates the policy magic string, version range, MLS flags, unknown-class handling flags, and compatibility table sizes. It then reads all symbol tables, validates required process class/transition permissions, reads TE avtabs, conditional rules, role transitions, role allow rules, filename transitions, object contexts, genfs contexts, range transitions, and type attribute maps before running bounds sanity checks.

`policydb_write()` performs the inverse serialization for supported policy versions. It writes the header, capability/permissive/neveraudit bitmaps, symbol tables, avtabs, conditionals, transitions, object contexts, genfs entries, range transitions, and type attribute maps into a caller-provided `policy_file`.

`policydb_destroy()` walks every owned allocation: symbol data, constraints, conditional data, avtabs, object contexts, genfs lists, role/range/file transition tables, role allow lists, type attribute maps, and policy bitmaps. `policydb_load_isids()` initializes a `sidtab` and imports policy initial SID contexts, with special compatibility handling for `SECINITSID_INIT`.

## Dependencies

The file depends on SELinux internal headers for policy structures, constraints, conditionals, MLS parsing, services conversion, avtabs, sidtabs, ebitmaps, and security constants. Kernel dependencies include allocation, endian conversion through `__le32` handling, auditing, rescheduling during large frees, and diagnostic logging.

## Integration Points

`services.c` calls `policydb_read()` during policy load and `policydb_write()` when userspace reads back the active policy. `sidtab.c` receives initial SID contexts through `policydb_load_isids()`. Runtime services rely on the indexes and search helpers for class/permission mapping, context string conversion, role transitions, filename transitions, range transitions, and policy capability checks.

## Risks

The binary format is versioned and tightly ordered; changing read/write ordering or compatibility counts breaks policy load and readback. Error paths must free partially built nested objects without double-freeing keys transferred into hash tables. Index arrays assume all primary values are in range and non-zero. Bounds, MLS, unknown-class, and object-context validation failures directly affect whether a policy can boot.

## Test/Build Signals

Build coverage should include SELinux with MLS, conditionals, Infiniband, filename transitions, neveraudit maps, and older compatible policy versions. Runtime signals include successful policy load, policy readback matching expected length, valid initial SID population, no leaks on rejected malformed policies, and expected audit/log messages for missing required process class or permissions.
