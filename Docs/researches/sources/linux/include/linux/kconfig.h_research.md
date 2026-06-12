# Research: sources/linux/include/linux/kconfig.h

## Purpose
`kconfig.h` provides macro logic for using Kconfig boolean/tristate symbols in C and preprocessor expressions.

## Important APIs and Data Structures
It includes generated autoconf data, defines endian markers from `CONFIG_CPU_BIG_ENDIAN`, and provides `IS_BUILTIN()`, `IS_MODULE()`, `IS_REACHABLE()`, and `IS_ENABLED()`. Internal macros implement placeholder-based `__is_defined()`, `__and()`, and `__or()`.

## Control Flow
The preprocessor expands `CONFIG_FOO` or `CONFIG_FOO_MODULE` through placeholder probes. `IS_ENABLED()` is true for built-in or module, while `IS_REACHABLE()` is false for built-in code trying to call module-only code.

## Dependencies
The header depends on `generated/autoconf.h` and Kconfig's convention of defining `CONFIG_FOO` for built-ins and `CONFIG_FOO_MODULE` for modules.

## Integration Points
Most kernel C code uses these macros to include or elide feature code safely. Header code can use them in expressions where `#ifdef` would be too coarse.

## Risks
The helpers only work correctly for boolean and tristate options. Misusing `IS_ENABLED()` instead of `IS_REACHABLE()` can create invalid built-in to module references.

## Test/Build Signals
Build matrix coverage with features set to `y`, `m`, and unset validates behavior. Link failures for built-in/module combinations are strong signals of incorrect reachability checks.
