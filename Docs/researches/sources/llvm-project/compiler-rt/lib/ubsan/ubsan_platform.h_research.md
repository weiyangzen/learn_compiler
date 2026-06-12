# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_platform.h

## Purpose

`ubsan_platform.h` centralizes the compile-time switch for whether the current target can build the full UBSan runtime.

## Important APIs and Data Structures

It defines `CAN_SANITIZE_UB` as true except for target combinations explicitly excluded by sanitizer platform macros.

## Control Flow

UBSan source files include this header and compile their real implementation only when `CAN_SANITIZE_UB` is enabled; otherwise the guarded code is omitted.

## Dependencies

It depends on `sanitizer_common/sanitizer_platform.h` for target OS/architecture macros.

## Integration Points

The header is used across UBSan runtime implementation files to keep unsupported platforms from building code that depends on unavailable runtime features.

## Risks

Incorrect platform gating can either break unsupported builds or silently remove UBSan support from a working target. The macro affects many translation units at once.

## Test and Build Signals

Build signals are compiler-rt configurations succeeding on supported and unsupported targets. Runtime signals are full UBSan handler availability only when `CAN_SANITIZE_UB` is true.
