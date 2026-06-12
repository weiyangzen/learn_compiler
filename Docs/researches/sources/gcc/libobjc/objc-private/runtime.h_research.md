# Research: sources/gcc/libobjc/objc-private/runtime.h

## Purpose
`objc-private/runtime.h` is the internal declaration hub tying together class-table setup, dispatch-table setup, thread support, runtime-wide mutex state, and a few shared helper hooks. It lets separate runtime translation units call each other without exposing those entry points publicly.

## Important APIs/Data Structures
Notable declarations include `__objc_add_class_to_hash`, `__objc_init_class_tables`, `__objc_init_dispatch_tables`, `__objc_install_premature_dtable`, `__objc_resolve_class_links`, `__objc_update_dispatch_table_for_class`, `__objc_init_thread_system`, `__objc_fini_thread_system`, `__objc_init_class`, `class_add_method_list`, `__objc_register_instance_methods_to_class`, `search_for_method_in_list`, `__objc_update_classes_with_methods`, `__objc_generate_gc_type_description`, and the globals `__objc_runtime_mutex` and `__objc_runtime_threads_alive`.

## Control Flow
The header itself contains no runtime execution, but it defines the internal call graph available to implementation files. `init.c` uses it to sequence startup, `methods.c` uses it to refresh classes after IMP changes, and any runtime component can rely on `__objc_runtime_mutex` as the shared serialization primitive.

## Dependencies
It depends on prior inclusion of Objective-C base types and thread-related types such as `objc_mutex_t`. It also pulls in standard headers like `<stdarg.h>`, `<stdio.h>`, `<ctype.h>`, `<stddef.h>`, and `<assert.h>` so includers inherit the basic C declarations those internals commonly need.

## Integration Points
This header is the glue between the listed bootstrap, reflection, GC, and synchronization sources and other runtime components that are not part of the current subset. It also publishes the single runtime mutex contract that many listed files explicitly rely on.

## Risks
Because this is a broad "kitchen sink" header, internal coupling is high and interface creep is easy. Changes to signatures, locking expectations, or initialization ordering here can ripple across multiple runtime source files and are harder to reason about than narrower subsystem interfaces.

## Test/Build Signals
Build success requires all declared internals to resolve across translation units. Runtime confidence comes from startup completing, mutex-protected operations avoiding deadlocks, and cross-module helpers like method updates and class registration behaving consistently.
