# Research: sources/gcc/libobjc/init.c

## Purpose
`init.c` is the runtime bootstrap and module-loader core for ABI version 8. It receives compiler-emitted module descriptors, initializes global runtime subsystems, registers classes/categories/protocols/selectors/statics, and coordinates delayed `+load` execution.

## Important APIs/Data Structures
The main public entry points are `__objc_exec_class`, `__objc_init_class`, and `__objc_force_linking`. Important private structures include `objc_class_tree` for superclass-before-subclass `+load` ordering and several `struct objc_list` chains for modules, unresolved classes, delayed categories, delayed protocols, and uninitialized statics. Global integration state includes `__objc_runtime_mutex`, `__objc_runtime_threads_alive`, `duplicate_classes`, and `__objc_load_methods`.

## Control Flow
On the first module load, `__objc_exec_class` initializes thread support, selector/class/dispatch tables, protocols, accessors, synchronization, and the global caches. For each incoming module it version-checks the module header, registers selector references, initializes classes, either attaches or defers categories, attempts static-instance fixups, drains deferred protocols when `Protocol` exists, conditionally sends `+load` in class-hierarchy order, and finally resolves class links once all superclasses and `Object` are available. Supporting helpers build and traverse class trees so `+load` runs once and in preorder from superclasses to subclasses.

## Dependencies
This file depends heavily on the listed private headers: `module-abi-8.h` for metadata layout, `runtime.h` and `selector.h` for subsystem entry points, `hash.h` and `objc-list.h` for internal containers, `protocols.h`, `accessors.h`, and `objc-sync.h` for subsystem initialization, and `error.h` for fatal version mismatches. It also relies on thread primitives from `objc/thr.h`.

## Integration Points
Every compiler-generated Objective-C module eventually enters the runtime through `__objc_exec_class`. The file stitches together selectors, protocols, categories, statics, `+load`, duplicate-class suppression, and the public `Object`/`Protocol` bootstrap path exposed by the headers under `sources/gcc/libobjc/objc/`.

## Risks
This file concentrates most startup complexity, so ordering bugs are the biggest risk: categories may arrive before classes, protocols before the `Protocol` class, and statics before their class objects exist. Locking is intentionally centralized in `__objc_runtime_mutex`; that avoids some deadlocks but makes bootstrap behavior sensitive to any helper that tries to take incompatible locks or invoke runtime code while holding a subsystem-local lock.

## Test/Build Signals
Healthy builds must link all referenced subsystem initializers and produce modules whose `version` and `size` match the runtime's expectations. Runtime validation is visible through successful class/category loading, one-time `+load` execution, static instance fixup, and the absence of unresolved-class stalls once `Object` and superclasses are present.
