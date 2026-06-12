# Research: sources/linux/include/linux/debugobjects.h

## Purpose
`debugobjects.h` declares the debug object tracker interface used to validate lifecycle transitions of kernel objects such as timers, work items, or other debug-instrumented objects.

## Important APIs/data structures
`enum debug_obj_state` models object states from none/init/inactive/active/destroyed/not-available. `struct debug_obj` is the internal tracked record with hash linkage, state, active state, object pointer or batch marker, and descriptor pointer. `struct debug_obj_descr` names an object class and provides optional hint, static-object detection, and fixup callbacks for failed init, activate, destroy, free, and assert-init checks.

The enabled API includes `debug_object_init()`, `debug_object_init_on_stack()`, `debug_object_activate()`, `debug_object_deactivate()`, `debug_object_destroy()`, `debug_object_free()`, `debug_object_assert_init()`, `debug_object_active_state()`, and early/memory initialization. `debug_check_no_obj_freed()` is additionally gated by `CONFIG_DEBUG_OBJECTS_FREE`.

## Control flow
An instrumented object type supplies a descriptor and calls debug-object hooks on each lifecycle transition. The tracker verifies the current state, optionally invokes descriptor fixups, updates state, and can check that freed memory does not contain active debug objects.

## Dependencies
The header depends on hlist/list support and spinlocks. Behavior is controlled by `CONFIG_DEBUG_OBJECTS` and `CONFIG_DEBUG_OBJECTS_FREE`; disabled configurations compile hooks to no-ops or benign return values.

## Integration points
It integrates lifecycle debugging into subsystems that can describe their object state machine. Descriptor callbacks let subsystem-specific code repair or classify invalid states while sharing common tracking infrastructure.

## Risks
Fixup callbacks can hide bugs if they repair too aggressively. Static-object detection must be correct to avoid false positives. Disabled builds remove all validation, so object lifecycle bugs may only appear under debug configurations.

## Test/build signals
Build signals include debug-objects enabled/disabled and free-check combinations. Runtime signals include lifecycle selftests for each descriptor type, detection of activate-before-init or free-while-active cases, and absence of false positives for static objects.
