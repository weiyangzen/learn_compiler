# Research: sources/linux/include/linux/moduleparam.h

## Purpose
`moduleparam.h` defines the metadata, macros, type checking, parsing hooks, and sysfs plumbing for kernel and module parameters.

## Important APIs/Data Structures
Important structures include `kernel_param_ops`, `kernel_param`, `kparam_string`, and `kparam_array`. Macros include `MODULE_INFO()`, `MODULE_PARM_DESC()`, `module_param*()`, callback variants, init-level parameter callbacks, `core_param*()`, string/array/hardware parameter helpers, and compile-time `param_check_*` helpers. It declares standard `param_ops_*` and set/get functions for integers, booleans, strings, char pointers, arrays, and parsing functions `parameq()`, `parameqn()`, and `parse_args()`.

## Control Flow
Parameter macros emit `.modinfo` strings and `__param` section entries. Boot and module insertion code calls `parse_args()` over the relevant parameter range and invokes each parameter's `set` operation. Sysfs setup exposes writable/readable parameters and uses module parameter locking around mutable values.

## Dependencies
It depends on array sizing, build assertions, compiler section attributes, init annotations, stringification, sysfs permission validation, and core kernel types.

## Integration Points
Used by modules, built-in drivers, boot command-line parsing, `/sys/module/*/parameters`, modinfo output, lockdown hardware-parameter restrictions, and module unload cleanup for dynamically allocated parameter storage.

## Risks
Permissions must be valid octal sysfs modes. Writable `charp` or callback parameters need locking and correct free hooks. Parameter names normalize dashes and underscores, so collisions are possible. Unsafe and hardware flags affect tainting and lockdown behavior.

## Test/Build Signals
Build signals include compile-time type checks and section emission. Runtime signals include boot parameter parsing, insmod parameter parsing, sysfs read/write behavior, array parsing, parameter cleanup on unload, and lockdown/taint behavior for flagged parameters.
