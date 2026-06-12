# Research: sources/linux/lib/test_dynamic_debug.c

## Purpose
- Exercises dynamic debug class maps and class-parameter handling by registering sysfs parameters that toggle category and verbosity classes, then emitting classified debug messages.

## Important APIs/Data Structures
- `module_param_cb(do_prints, ...)` exposes a trigger whose get/set callbacks call `do_prints()`.
- `DECLARE_DYNDBG_CLASSMAP()` defines disjoint bit, disjoint name, numeric level, and named level maps.
- `DD_SYS_WRAP()` creates `p_*` and `T_*` class parameter callbacks backed by `param_ops_dyndbg_classes`.
- `__pr_debug_cls()` is wrapped by `prdbg(SYM)` to emit class-tagged debug sites.

## Control Flow
- Module load emits initialization debug messages and calls `do_prints()` once.
- Reading or writing the `do_prints` module parameter calls `do_cats()` and `do_levels()` to exercise all mapped classes.
- Users can alter class enablement through the generated dynamic-debug class parameters before triggering output again.

## Dependencies
- Depends on the dynamic debug infrastructure in `<linux/module.h>` and classmap support compiled into the kernel.
- Relies on module parameter sysfs plumbing and `pr_debug()` dynamic-debug callsite registration.

## Integration Points
- Integrates with `/sys/module/test_dynamic_debug/parameters/*` and the dynamic debug control interface.
- The class names and enum values test the shared 0-30 class-id namespace and map-base handling.

## Risks
- Class map bases must align with the first enum value; otherwise parameter writes can toggle the wrong callsites.
- This module validates visibility and control paths, but it does not assert output automatically; log inspection or selftest scripting is needed.

## Test/Build Signals
- Build signal is successful expansion of the classmap macros and parameter callbacks.
- Runtime signal is expected `test_dd:` debug output after enabling classes and triggering `do_prints` through sysfs.
