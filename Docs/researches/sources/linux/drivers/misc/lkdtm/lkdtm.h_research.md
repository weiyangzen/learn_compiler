# Research: sources/linux/drivers/misc/lkdtm/lkdtm.h

## Purpose
This header defines LKDTM's shared crash category contract, logging helpers, exported category declarations, and init/exit prototypes used by the module core and category implementations.

## Important APIs/Data Structures
`struct crashtype` maps a string name to a `void (*func)(void)` action. `CRASHTYPE(name)` creates entries by pairing the stringified name with `lkdtm_<name>`. `struct crashtype_category` groups arrays of crashtypes. `pr_expected_config()` and `pr_expected_config_param()` explain whether a survived test is expected based on Kconfig and, for built-in LKDTM, parsed boot parameters.

## Control Flow
Category source files define local `crashtype` arrays and export one category. `core.c` includes those categories in its lookup table and dispatches by name. When LKDTM is built in rather than as a module, `lkdtm_check_bool_cmdline()` is available to interpret boot parameter state for expected-config messages.

## Dependencies
The header depends on kernel logging, Kconfig predicates through `IS_ENABLED()`, and the global `lkdtm_kernel_info` string prepared by `core.c`.

## Integration Points
Every LKDTM category file includes this header. The declarations cover bugs, heap, permissions, refcount, usercopy, stackleak, CFI, fortify, and PowerPC-specific categories, plus category lifecycle hooks.

## Risks
The macro naming convention is strict: a `CRASHTYPE(FOO)` entry requires a matching `lkdtm_FOO()` function. Expected-config messages are diagnostic only and do not enforce protection.

## Test/Build Signals
Compile failures here usually indicate a missing category symbol or mismatched crashtype function. Runtime logs prefixed with `lkdtm:` use the shared `pr_fmt`.
