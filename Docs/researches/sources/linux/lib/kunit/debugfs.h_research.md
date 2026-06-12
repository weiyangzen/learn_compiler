# Research: sources/linux/lib/kunit/debugfs.h

## Purpose
This header declares KUnit debugfs lifecycle functions and provides no-op stubs when debugfs support is disabled.

## Important APIs and Data Structures
- `kunit_debugfs_create_suite()`
- `kunit_debugfs_destroy_suite()`
- `kunit_debugfs_init()`
- `kunit_debugfs_cleanup()`
- All functions accept or operate on `struct kunit_suite` state from `<kunit/test.h>`.

## Control Flow
There is no runtime control flow in the header except compile-time selection. Under `CONFIG_KUNIT_DEBUGFS`, functions are externally implemented in `debugfs.c`; otherwise inline empty implementations are used.

## Dependencies
The header depends on `<kunit/test.h>` for suite declarations and on `CONFIG_KUNIT_DEBUGFS` for conditional compilation.

## Integration Points
KUnit core code can call these helpers unconditionally without scattering debugfs config checks. This isolates optional debugfs support behind a stable internal interface.

## Risks
When debugfs is disabled, calls compile away silently, so callers must not rely on logs or debugfs files existing. The header does not enforce any lifetime rules; those are implemented in `debugfs.c`.

## Test/Build Signals
Builds with and without `CONFIG_KUNIT_DEBUGFS` validate both declaration and no-op paths. Runtime behavior only exists when the config is enabled.
