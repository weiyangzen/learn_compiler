# Research: sources/gcc/libobjc/protocols.c

## Purpose
This file implements protocol registration, lookup, class protocol attachment, conformance checks, and protocol metadata copying for the GNU Objective-C runtime.

## Important APIs/Data Structures
- Global protocol registry:
  - `static cache_ptr __protocols_hashtable`
  - `static objc_mutex_t __protocols_hashtable_lock`
- Initialization helpers:
  - `__objc_protocols_init()`
  - `__objc_protocols_add_protocol(const char *, struct objc_protocol *)`
- Public APIs:
  - `objc_getProtocol`
  - `objc_copyProtocolList`
  - `class_addProtocol`
  - `class_conformsToProtocol`
  - `class_copyProtocolList`
  - `protocol_conformsToProtocol`
  - `protocol_isEqual`
  - `protocol_getName`
  - `protocol_getMethodDescription`
  - `protocol_copyMethodDescriptionList`
  - `protocol_getProperty`
  - `protocol_copyPropertyList`
  - `protocol_copyProtocolList`
- Runtime structures accessed directly:
  - `struct objc_protocol`
  - `struct objc_protocol_list`
  - `struct objc_method_description_list`
  - class field `class_->protocols`

## Control Flow
- Startup path:
  - `__objc_protocols_init` allocates a mutex and a string-keyed hash table.
  - `__objc_protocols_add_protocol` inserts only the first protocol instance for a given name.
- Registry queries:
  - `objc_getProtocol` validates `name`, then locks, looks up by name, unlocks, and returns the `Protocol *`.
  - `objc_copyProtocolList` locks, counts hash nodes, allocates a NULL-terminated array, copies values, unlocks, and sets the optional count.
- Class attachment:
  - `class_addProtocol` rejects nils, duplicate conformance, and non-`Protocol` objects; under `__objc_runtime_mutex` it prepends a one-element `objc_protocol_list` to the class.
  - `class_conformsToProtocol` locks runtime state, walks the class’s adopted protocol lists, and recursively checks nested protocol conformance.
  - `class_copyProtocolList` locks, counts all directly attached protocols, copies them into a malloc buffer, and returns a NULL-terminated list.
- Protocol introspection:
  - `protocol_conformsToProtocol` short-circuits on identity, class mismatch, or name equality, then recursively walks adopted protocols without locking because protocols are treated as immutable.
  - `protocol_isEqual` treats equality as same-name equality after validating both are `Protocol` objects.
  - `protocol_getMethodDescription` selects instance vs class method lists and scans for a matching selector; optional methods are unsupported in the current ABI.
  - `protocol_copyMethodDescriptionList` copies only required-method lists and appends a `{NULL, NULL}` terminator.
  - `protocol_getProperty` and `protocol_copyPropertyList` intentionally return no data because the current ABI lacks protocol property metadata.
  - `protocol_copyProtocolList` counts and copies directly adopted protocols.

## Dependencies
- Includes:
  - `objc/runtime.h`
  - `objc/thr.h`
  - `objc-private/module-abi-8.h`
  - `objc-private/runtime.h`
  - `objc-private/hash.h`
  - `objc-private/protocols.h`
  - `<stdlib.h>`
- Uses `objc_hash_*` for registry storage and `objc_mutex_*` / `__objc_runtime_mutex` for synchronization.
- Calls `objc_lookUpClass("Protocol")` to validate protocol objects dynamically.

## Integration Points
- Startup initialization is expected from `init.c`.
- Class mutation integrates with runtime class metadata and can be triggered by dynamic loading or categories, which is why class-side operations use `__objc_runtime_mutex`.
- Selector comparison is delegated to `sel_isEqual`, linking protocol method metadata to selector registration logic.
- External frameworks performing reflection depend on the list-copy APIs and NULL-terminated buffers allocated with `malloc`.

## Risks
- The registry deduplicates only by name and assumes same-name protocols are identical; conflicting definitions would be silently ignored.
- Several APIs explicitly reflect traditional ABI limitations: optional protocol methods and protocol properties are unsupported.
- Protocol immutability is assumed to skip locking during recursive walks; if that invariant changes, races appear immediately.
- `class_conformsToProtocol` does not traverse superclasses, which may surprise callers expecting Objective-C Foundation-style behavior.

## Test/Build Signals
- The file’s locking split is a clear test signal: registry operations should be stressed concurrently, and class protocol mutation should be checked under concurrent loading scenarios.
- ABI-limited paths should have negative tests: optional methods and properties should return empty results rather than garbage.
- Array-returning APIs consistently use malloc plus NULL terminators, which should be validated by API-level tests.
