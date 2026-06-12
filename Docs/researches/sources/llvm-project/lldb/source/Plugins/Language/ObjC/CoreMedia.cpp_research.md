# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CoreMedia.cpp

## Purpose
This file implements the LLDB summary provider for CoreMedia `CMTime`. It formats the time value, timescale, and special flag states into readable text.

## Important APIs/data structures
The exported function is `CMTimeSummaryProvider`. It uses `CompilerType` and `TypeSystem` to create synthetic children by fixed offsets for a 64-bit signed value, 32-bit signed timescale, and 32-bit flags field. It uses `Flags` to inspect low-byte CoreMedia flags.

## Control flow
The provider validates the value's compiler type and type system, builds integer types for expected fields, and fetches fields at offsets 0, 8, and 12. It checks special flags for indefinite, positive infinity, and negative infinity. If no special flag applies, it formats according to `timescale`: zero fails, one prints seconds, two half seconds, three thirds of a second, and other values as `value timescale-ths of a second`.

## Dependencies
The file depends on `CoreMedia.h`, LLDB `Flags`, `Log`, `TypeSystem`, `Target`, `ValueObject`, and C integer format macros. It intentionally fetches by offset to work when full debug information is unavailable.

## Integration points
The declaration is in `CoreMedia.h` and the source is built into `lldbPluginObjCLanguage`. Formatter registration can bind `CMTime` to this provider so CoreMedia values display clean summaries in LLDB.

## Risks
The provider assumes the `CMTime` ABI layout: 64-bit value at offset 0, 32-bit timescale at offset 8, and 32-bit flags at offset 12. It masks only the low byte of flags. It does not inspect epoch or other fields. Timescale zero returns no summary.

## Test/build signals
Tests should cover indefinite, positive infinity, negative infinity, zero timescale, and representative timescales 1, 2, 3, and arbitrary values. Build signal is successful ObjC plugin compilation; runtime signal is stable summaries even with limited debug info.
