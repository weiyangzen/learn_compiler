# Research: sources/gcc/libobjc/selector.c

## Purpose
This file implements selector registration and lookup for the GNU Objective-C runtime, including typed selectors, selector table initialization, module/class method-list registration, and support for root-class promotion of instance methods to class methods.

## Important APIs/Data Structures
- Global selector tables:
  - `__objc_selector_array`: selector-id -> list of `SEL`
  - `__objc_selector_names`: selector-id -> name string
  - `__objc_selector_hash`: name -> selector-id
  - `__objc_selector_max_index`
- Initialization and registration helpers:
  - `__objc_init_selector_tables`
  - `__objc_register_selectors_from_module`
  - `__objc_register_selectors_from_class`
  - `__objc_register_selectors_from_list`
  - `__objc_register_selectors_from_description_list`
  - `__objc_register_instance_methods_to_class`
- Public APIs:
  - `sel_isEqual`
  - `sel_getTypedSelector`
  - `sel_copyTypedSelectorList`
  - `sel_getName`
  - `sel_getTypeEncoding`
  - `sel_registerName`
  - `sel_registerTypedName`
  - `sel_getUid`
- Internal helpers:
  - `sel_types_match`
  - `sel_get_any_uid`
  - `sel_is_mapped`
  - `pool_alloc_selector`
  - `__sel_register_typed_name`
- Uses `struct objc_list` to store multiple typed selectors under a shared name.

## Control Flow
- `__objc_init_selector_tables` builds the initial sparse arrays and string hash.
- Bulk registration paths walk arrays or linked method lists and replace raw name pointers with interned `SEL` objects under `__objc_runtime_mutex`.
- `__objc_register_instance_methods_to_class` is specific to root classes:
  - scans instance methods
  - copies non-duplicated ones into a synthetic class-method list
  - attaches that list to the meta-class
  - refreshes the meta-class dispatch table
- `sel_isEqual` compares `sel_id` values and handles NULL selectors explicitly.
- `sel_getTypedSelector` finds exactly one compatible typed selector for a name; if conflicting types are present, it returns `NULL`.
- `sel_copyTypedSelectorList` counts and copies all selectors registered for a name into a NULL-terminated malloc buffer.
- `sel_getName` validates the selector ID range against `__objc_selector_max_index` and returns the stored name.
- `__sel_register_typed_name` is the core mutation path:
  - look up existing name -> selector-id
  - scan the existing selector list for an exact/compatible type match
  - reuse the existing selector if found
  - otherwise allocate or reuse a selector object
  - copy name/types only when input strings are not constant
  - create a new selector ID on the first occurrence of a name
  - update hash, sparse arrays, and per-name selector list
  - grow `__objc_uninstalled_dtable` so dispatch tables can index the new selector ID
- `sel_registerName`, `sel_registerTypedName`, and `sel_getUid` are thin locked wrappers around the core helper.

## Dependencies
- Includes:
  - `objc/runtime.h`
  - `objc/thr.h`
  - `objc-private/hash.h`
  - `objc-private/objc-list.h`
  - `objc-private/module-abi-8.h`
  - `objc-private/runtime.h`
  - `objc-private/sarray.h`
  - `objc-private/selector.h`
  - `<stdlib.h>`
- Depends on `__objc_runtime_mutex` for selector-table mutation and on sparse arrays for storage.
- Calls into `sendmsg.c` infrastructure via `__objc_update_dispatch_table_for_class`, `search_for_method_in_list`, and the external `__objc_uninstalled_dtable`.

## Integration Points
- Module/class loading paths call the bulk registration helpers so compiled metadata becomes runtime `SEL` objects.
- Message dispatch depends on stable selector IDs and on the guarantee that uninstalled dispatch tables are resized when new selectors appear.
- Protocol support reuses the same typed-selector machinery through method-description registration.

## Risks
- GNU selectors are typed, unlike Apple’s typical untyped model; conflicts by shared name but incompatible types return `NULL` in some APIs and must be handled carefully by callers.
- Selector objects allocated from the pool are intentionally never freed, so long-running processes depend on selector interning discipline.
- The code assumes module-provided constant strings can be stored by pointer; incorrect `is_const` usage would create dangling references.
- Dispatch-table capacity is coupled to selector registration. Any bug in `sarray_realloc(__objc_uninstalled_dtable, ...)` would surface as method lookup failures.

## Test/Build Signals
- Root-class method promotion and typed-selector conflict behavior are clear high-value test cases.
- Concurrency tests should validate that selector registration under the runtime mutex remains consistent and that lookup APIs return stable IDs/names.
- Memory behavior can be inspected indirectly through dispatch table growth and selector count progression.
