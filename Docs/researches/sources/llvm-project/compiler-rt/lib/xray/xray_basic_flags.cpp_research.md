# Research: sources/llvm-project/compiler-rt/lib/xray/xray_basic_flags.cpp

## Purpose

`xray_basic_flags.cpp` initializes and registers flags specific to XRay basic logging mode.

## Important APIs and Data Structures

It defines global `xray_basic_flags_dont_use_directly`, `BasicFlags::setDefaults()`, and `registerXRayBasicFlags()`.

## Control Flow

Defaults are assigned by expanding `xray_basic_flags.inc`; registration expands the same file to bind each option to the sanitizer flag parser.

## Dependencies

It depends on `xray_basic_flags.h`, sanitizer flag parser APIs, and the `XRAY_FLAG` X-macro entries in `xray_basic_flags.inc`.

## Integration Points

Basic logging initialization reads these flags to choose duration thresholds, maximum shadow-stack depth, and per-thread buffer size.

## Risks

Flag names/defaults directly affect trace volume and memory use. Parser registration must stay synchronized with the `BasicFlags` fields.

## Test and Build Signals

Runtime signals include default basic logging options taking effect and user-provided basic-mode options changing function-duration filtering, stack depth, and thread buffer size.
