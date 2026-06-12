# Research: sources/linux/include/linux/kasan-enabled.h

## Purpose
`kasan-enabled.h` centralizes runtime and compile-time checks for whether KASAN is active. It supports architectures that defer enabling KASAN and hardware tag-based KASAN.

## Important APIs and Data Structures
The key APIs are `kasan_enabled()`, `kasan_enable()`, and `kasan_hw_tags_enabled()`. For deferred or hardware-tag modes it declares `kasan_flag_enabled` as a false static key.

## Control Flow
When `CONFIG_ARCH_DEFER_KASAN` or `CONFIG_KASAN_HW_TAGS` is set, `kasan_enabled()` checks a static branch and `kasan_enable()` enables it. Otherwise `kasan_enabled()` is a compile-time `IS_ENABLED(CONFIG_KASAN)` check and `kasan_enable()` is a no-op.

## Dependencies
The header depends on `linux/static_key.h` and configuration macros.

## Integration Points
Most KASAN wrapper functions in `kasan.h` call `kasan_enabled()` before invoking runtime implementations. Hardware tag code uses `kasan_hw_tags_enabled()` to distinguish tag mode from other configurations.

## Risks
Static-key initialization and early boot ordering matter for deferred modes. Assuming compile-time `CONFIG_KASAN` implies runtime enabled is wrong for hardware/deferred configurations.

## Test/Build Signals
Build signals include deferred KASAN, hardware tags, regular KASAN, and no-KASAN builds. Runtime signals include KASAN activation during boot and correct no-op behavior before enabling in deferred modes.
