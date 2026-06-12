# Research: sources/linux/include/kunit/visibility.h

## Purpose
This header provides small macros that make internal symbols visible only when KUnit support is enabled. It helps production code expose test-only seams without exporting them in normal builds.

## Important APIs/Data Structures
`VISIBLE_IF_KUNIT` expands to nothing under KUnit and to `static` otherwise. `EXPORT_SYMBOL_IF_KUNIT(symbol)` exports into the `EXPORTED_FOR_KUNIT_TESTING` namespace only when KUnit is enabled.

## Control Flow
There is no runtime flow. The behavior is entirely preprocessor and linker driven by `IS_ENABLED(CONFIG_KUNIT)`.

## Dependencies
It depends on Kconfig evaluation and, for enabled exports, the module symbol export infrastructure.

## Integration Points
Production source files use `VISIBLE_IF_KUNIT` on functions that unit tests need to call. Test modules importing exported symbols must use the documented namespace import.

## Risks
Overusing this macro can increase the visible API surface in KUnit builds. Forgetting the module namespace import causes test module link/load failures. Changing `static` visibility can also affect warnings for unused functions.

## Test/Build Signals
KUnit-enabled builds should expose the intended symbols and namespace exports. Non-KUnit builds should keep symbols local and avoid extra exported ABI.
