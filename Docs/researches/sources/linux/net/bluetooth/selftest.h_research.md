# Research: sources/linux/net/bluetooth/selftest.h

## Purpose
`selftest.h` declares or stubs the Bluetooth selftest entry point based on build configuration.

## Important APIs/Data Structures
- `bt_selftest()` is declared when selftests are enabled and Bluetooth is built as a module.
- Otherwise, `bt_selftest()` is a static inline function returning 0.

## Control Flow
The header uses `IS_ENABLED(CONFIG_BT_SELFTEST) && IS_MODULE(CONFIG_BT)` to select the module-init entry point. Built-in Bluetooth selftests are not called through this header; they are scheduled from `selftest.c` via `late_initcall()`.

## Dependencies
It depends on Kconfig helper macros being available from normal kernel include context. No Bluetooth-specific types are required.

## Integration Points
Bluetooth core initialization can call `bt_selftest()` unconditionally in module builds. The inline stub lets non-selftest and built-in configurations compile without extra call-site conditionals.

## Risks
The behavior differs intentionally between module and built-in builds. If callers assume the inline stub runs built-in selftests, they would miss that built-in execution is handled separately by `late_initcall()` in `selftest.c`.

## Test/Build Signals
Build matrix coverage should include `CONFIG_BT_SELFTEST=n`, selftest enabled with `CONFIG_BT=m`, and selftest enabled with `CONFIG_BT=y`. The module case should resolve an external `bt_selftest()` symbol; the other cases should inline to success.
