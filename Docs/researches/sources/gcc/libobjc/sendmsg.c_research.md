# Research: sources/gcc/libobjc/sendmsg.c

## Purpose
This file implements Objective-C message lookup and dispatch-table management for the GNU runtime. It is the core of method resolution, forwarding, `+initialize` sequencing, and dispatch-table installation for classes and meta-classes.

## Important APIs/Data Structures
- Global dispatch state:
  - `struct sarray *__objc_uninstalled_dtable`
  - forwarding hooks `__objc_msg_forward` and `__objc_msg_forward2`
  - `selector_resolveClassMethod`, `selector_resolveInstanceMethod`
  - `static cache_ptr prepared_dtable_table`
- Public/runtime-visible entry points:
  - `__objc_get_forward_imp`
  - `class_getMethodImplementation`
  - `method_get_imp`
  - `class_respondsToSelector`
  - `objc_msg_lookup`
  - `objc_msg_lookup_super`
  - `__objc_init_dispatch_tables`
  - `__objc_install_premature_dtable`
  - `__objc_update_dispatch_table_for_class`
  - `class_add_method_list`
  - `class_getInstanceMethod`
  - `class_getClassMethod`
  - `class_addMethod`
  - `class_replaceMethod`
  - `__objc_print_dtable_stats`
- Key internal helpers:
  - `__objc_resolve_class_method`
  - `__objc_resolve_instance_method`
  - `get_implementation`
  - `get_imp`
  - `__objc_responds_to`
  - `__objc_send_initialize`
  - `__objc_install_methods_in_dtable`
  - `search_for_method_in_hierarchy`
  - `search_for_method_in_list`
  - forwarding shims `__objc_word_forward`, `__objc_double_forward`, `__objc_block_forward`, `__objc_forward`
  - prepared-dtable helpers `__objc_install_dtable_for_class`, `__objc_prepare_dtable_for_class`, `__objc_prepared_dtable_for_class`, `__objc_get_prepared_imp`, `__objc_install_prepared_dtable_for_class`

## Control Flow
- Forwarding selection:
  - `__objc_get_forward_imp` first asks custom hooks, then falls back to built-in forwarding based on selector return type encoding.
- Method resolution:
  - `__objc_resolve_class_method` and `__objc_resolve_instance_method` look up the resolver selector, invoke it, and re-check the appropriate dispatch table.
- Fast lookup path:
  - `get_imp` and `objc_msg_lookup` first probe the current dispatch table directly.
  - On a miss, they delegate to `get_implementation`.
- `get_implementation` handles the slow path:
  - if the class dtable is still `__objc_uninstalled_dtable`, lock and install or prepare it
  - if initialization is in progress, use the prepared table
  - if the installed table still misses, try class/instance resolver methods
  - if unresolved, return a forwarding IMP
- `objc_msg_lookup_super` skips receiver-class lookup and starts from `super_class`.
- Startup:
  - `__objc_init_dispatch_tables` creates the shared uninstalled sparse array and interns the resolver selectors.
  - `__objc_install_premature_dtable` marks a class as needing installation on first message send.
- `+initialize` sequencing:
  - `__objc_install_dtable_for_class` ensures superclass preparation, prepares a private dtable, sends `+initialize` exactly once, and only then installs the prepared table.
  - `__objc_send_initialize` recursively initializes superclasses, generates GC type descriptions, and invokes `+initialize` if implemented.
- Dispatch-table population:
  - `__objc_prepare_dtable_for_class` clones the superclass dtable or creates a new one, then overlays local methods.
  - `__objc_install_methods_in_dtable` recurses to install older method lists first so later category methods override earlier class methods.
  - `__objc_update_dispatch_table_for_class` rebuilds one class and then all subclasses after method list changes.
- Method mutation/introspection:
  - `class_add_method_list` registers selectors, prepends the list, and refreshes the dtable.
  - `class_addMethod` handles classes under construction differently from live classes.
  - `class_replaceMethod` replaces in place when found, otherwise falls back to `class_addMethod`.
  - `class_getInstanceMethod` / `class_getClassMethod` search hierarchy and may trigger resolver methods.
- Forwarding fallback:
  - `__objc_forward` tries `forward::`, then `doesNotRecognize:`, then aborts with a formatted error.

## Dependencies
- Includes runtime/public headers plus GCC target headers:
  - `objc/runtime.h`, `objc/message.h`, `objc/thr.h`
  - `objc-private/common.h`, `objc-private/error.h`, `objc-private/runtime.h`, `objc-private/hash.h`, `objc-private/sarray.h`, `objc-private/selector.h`
  - `tconfig.h`, `coretypes.h`, `runtime-info.h`
  - `<assert.h>`, `<string.h>`
- Depends on selector registration, sparse array storage, runtime class flags/macros from `module-abi-8.h`, and the global runtime mutex.

## Integration Points
- This file is the hub between selector intern tables, class metadata, sparse dispatch tables, runtime class-link resolution, garbage-collector metadata generation, and user-visible message sends.
- Dynamic method resolution integrates directly with Objective-C class methods `+resolveClassMethod:` and `+resolveInstanceMethod:`.
- Foundation-style forwarding integrates through the custom forward hooks or the `forward::` / `doesNotRecognize:` methods.
- Category loading and runtime method addition rely on `class_add_method_list` plus dispatch-table rebuild propagation.

## Risks
- Correctness depends on delicate initialization ordering: no other thread may use a class before `+initialize` finishes, yet self-messages during initialization must still work through prepared tables.
- The forwarding fallback uses `__builtin_apply`-based machinery, which the file itself calls out as a FIXME that should eventually use `libffi`.
- Dispatch-table updates recurse over subclass trees and can be expensive or difficult to reason about under concurrent mutation.
- Several fast paths assume selectors are mapped and sparse-array lookups are race-safe for readers; changes to selector or sarray invariants could break dispatch globally.

## Test/Build Signals
- Critical behavior to test:
  - first-message dispatch table installation
  - `+initialize` ordering across superclass/subclass chains
  - category override precedence
  - `+resolve*Method:` fallback
  - forwarding for object, floating, and struct returns
  - method addition/replacement on live classes
- `__objc_print_dtable_stats` exposes runtime memory signals for dispatch-table growth.
- Build portability risk is highest around the forwarding implementation and target ABI differences for returned aggregates.
