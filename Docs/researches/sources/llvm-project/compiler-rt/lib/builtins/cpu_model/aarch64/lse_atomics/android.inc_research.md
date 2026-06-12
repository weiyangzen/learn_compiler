# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/lse_atomics/android.inc

## Purpose
Implements Android-specific detection for AArch64 Large System Extensions atomics.

## Important APIs/Data Structures
Writes the hidden global `__aarch64_have_lse_atomics`. It uses auxv/HWCAP atomics when available and also checks Android system properties for known CPU-family exceptions.

## Control Flow
The fragment reads hardware capability state, applies Android-specific property logic, and sets the global boolean if LSE atomics are safe to use.

## Dependencies
Depends on `string.h`, `sys/system_properties.h`, surrounding `aarch64/hwcap.inc`, and Android auxv declarations included by `aarch64.c`.

## Integration Points
Included by `aarch64.c` for `__ANDROID__` before out-of-line atomic helpers query the global.

## Risks
Android device quirks make false positives dangerous because out-of-line atomics may execute unsupported instructions. Property parsing must remain conservative.

## Test/Build Signals
Build on Android API levels with the required property headers. Runtime tests should compare against known LSE-capable and non-LSE Android devices.
