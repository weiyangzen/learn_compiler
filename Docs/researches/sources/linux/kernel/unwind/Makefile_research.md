# Research: sources/linux/kernel/unwind/Makefile

## Purpose

This Makefile selects the user-space unwind implementation objects for the kernel build.

## Important APIs/Data Structures

The only build rule is `obj-$(CONFIG_UNWIND_USER) += user.o deferred.o`, which compiles `user.c` and `deferred.c` when user unwinding is enabled.

## Control Flow

There is no runtime flow. Kbuild expands the conditional object list based on `CONFIG_UNWIND_USER`.

## Dependencies

The rule depends on Kbuild's `obj-*` convention and on the configuration symbol `CONFIG_UNWIND_USER`.

## Integration Points

The Makefile connects the generic user unwinder and deferred-unwind infrastructure to the kernel build. Disabling `CONFIG_UNWIND_USER` excludes both files from compilation.

## Risks

The file is intentionally minimal; the main risk is configuration drift where headers expose unwind APIs but this object rule does not include the needed implementation objects.

## Test/Build Signals

Builds with `CONFIG_UNWIND_USER=y` should compile and link `user.o` and `deferred.o`. Builds without the option should not reference their exported functions unless stubs are provided elsewhere.
