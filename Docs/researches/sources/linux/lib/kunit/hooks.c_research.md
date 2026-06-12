# Research: sources/linux/lib/kunit/hooks.c

## Purpose
This file defines the global KUnit hook state that must be available even when the KUnit framework itself is built as a module.

## Important APIs and Data Structures
- `DEFINE_STATIC_KEY_FALSE(kunit_running)` declares a static key indicating whether KUnit is currently running.
- `struct kunit_hooks_table kunit_hooks` holds hook function pointers.
- Both symbols are exported.

## Control Flow
There is no runtime control flow in this file. It only defines storage for global hook state.

## Dependencies
The file depends on `<kunit/test-bug.h>` for the static key and hook table declarations and on export support through macros used by that header context.

## Integration Points
`hooks-impl.h` installs concrete KUnit hook implementations into `kunit_hooks`. Code that must work whether KUnit is built-in or modular can check `kunit_running` or call through `kunit_hooks`.

## Risks
The hook table starts zero-initialized; callers must tolerate missing hooks until KUnit installs them. Because this object is built in whenever KUnit is enabled, symbol visibility and ABI expectations matter for modular KUnit.

## Test/Build Signals
The Makefile explicitly builds `hooks.o` as built-in when `CONFIG_KUNIT` is set. Runtime signals include successful static-stub redirection and current-test failure hooks after installation.
