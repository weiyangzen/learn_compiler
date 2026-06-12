# Research: sources/llvm-project/compiler-rt/lib/asan/asan_globals.cpp

## Purpose
This file implements global-variable registration, redzone poisoning, ODR violation detection, dynamic-initialization-order checking, and global metadata queries.

## Important APIs/Data Structures
Key structures include `GlobalListNode`, `DynInitGlobal`, `GlobalRegistrationSite`, `GlobalsByIndicator`, and `DynInitGlobals`. Public interfaces include `__asan_register_globals`, `__asan_unregister_globals`, image/ELF registration wrappers, `__asan_before_dynamic_init`, `__asan_after_dynamic_init`, `GetGlobalsForAddress`, and global-print helpers.

## Control Flow
Registration records a stack id, validates alignment, detects ODR violations using an indicator byte or pre-existing poisoned memory, poisons redzones, stores globals in global lists, and tracks dynamic-init globals by module. Dynamic init hooks poison globals from other modules before a TU initializer and unpoison afterward. Unregistration unpoisons but does not remove list nodes.

## Dependencies
It depends on ASan interceptors, mapping, poisoning, report, stack, stats, suppressions, thread state, sanitizer mutex/list/map/vector, StackDepot, and symbolizer.

## Integration Points
Compiler instrumentation emits calls for global registration and dynamic init hooks. Platform files implement `AsanApplyToGlobals` for image enumeration. Report code uses global lookup and location formatting.

## Risks
Global state is protected by `mu_for_globals`; missed locking risks races. ODR indicator semantics depend on compiler-emitted metadata. The list intentionally retains unregistered globals, which trades speed for historical reporting.

## Test/Build Signals
Tests should cover global overflow reports, ODR suppression, dynamic-init-order diagnostics, Windows padding metadata, ELF/image registration flags, and pre-main unpoisoning behavior.
