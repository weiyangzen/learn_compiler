# Research: sources/linux/security/selinux/ss/symtab.c

## Purpose

`symtab.c` implements SELinux symbol tables as string-keyed wrappers around the generic SELinux `hashtab`. It provides hashing, comparison, initialization, insertion, and lookup for policy symbols.

## Important APIs/Data Structures

- `symhash()` implements a djb2a-style hash over NUL-terminated strings.
- `symcmp()` compares keys with `strcmp()`.
- `symtab_key_params` binds the hash and comparison functions for hashtab operations.
- Public functions: `symtab_init()`, `symtab_insert()`, and `symtab_search()`.

## Control Flow

`symtab_init()` clears the primary-name count and initializes the underlying hashtab to the requested size. `symtab_insert()` inserts an already allocated symbol name and datum pointer into the hashtab. `symtab_search()` looks up a const string key and returns the associated policy datum pointer or NULL.

## Dependencies

The file depends on Linux string and errno headers and on SELinux `hashtab` through `symtab.h`. Ownership of inserted keys and datums is managed by the policydb destroy callbacks, not by this wrapper.

## Integration Points

`policydb.c` uses symbol tables for all policy namespaces: commons, classes, roles, types, users, booleans, sensitivities, and categories. `services.c` uses `symtab_search()` for context parsing, audit rule initialization, boolean preservation, and class/permission enumeration.

## Risks

The hash function assumes stable NUL-terminated string keys. Inserted keys must remain allocated for the table lifetime. Duplicate-key handling and memory cleanup depend on `hashtab_insert()` semantics and caller error paths.

## Test/Build Signals

Build signals are simple compilation with `hashtab` available. Runtime signals include successful policy loads with many symbols, correct lookup of class/user/role/type names, and no leaked keys/datums after policy load failure or destruction.
