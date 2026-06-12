# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CF.cpp

## Purpose
This file implements LLDB summary providers for selected CoreFoundation values: `CFAbsoluteTime`, `CFBag`, `CFBitVector`, and `CFBinaryHeap`. The summaries translate raw CoreFoundation object memory into readable counts, bit strings, or dates.

## Important APIs/data structures
The exported providers are `CFAbsoluteTimeSummaryProvider`, `CFBagSummaryProvider`, `CFBitVectorSummaryProvider`, and `CFBinaryHeapSummaryProvider`. They use `ObjCLanguageRuntime::ClassDescriptor` to verify CoreFoundation type identity, `Process` memory reads for private fields, and `Language::GetFormatterPrefixSuffix` for language-specific quoting/prefix rules.

## Control flow
`CFAbsoluteTimeSummaryProvider` adds the value to the Cocoa epoch from `GetOSXEpoch`, formats local time, and writes a timestamp. `CFBagSummaryProvider` validates the class as `__CFBag` or `const struct __CFBag`, reads the count at `object + 2 * ptr_size + 4`, and prints value count text. `CFBitVectorSummaryProvider` validates bit-vector class names, reads bit count and data pointer, caps memory reads at 1024 bytes, and prints bits from the target buffer while avoiding extra bits in the last byte. `CFBinaryHeapSummaryProvider` validates heap class names, reads a 32-bit count at `object + 2 * ptr_size`, and prints item count text.

## Dependencies
The implementation depends on `CF.h`, ObjC runtime class descriptors, LLDB `Process`, `Target`, `StackFrame`, `ValueObject`, `DataBufferHeap`, `Status`, `Stream`, `Language`, and `TypeSystemClang`. It reuses `GetOSXEpoch` from Cocoa formatter code.

## Integration points
These summary providers are declared in `CF.h` and compiled into `lldbPluginObjCLanguage` through the ObjC plugin CMake file. They participate in LLDB type summaries for CoreFoundation references and use language plugins to format prefixes/suffixes consistently with Objective-C display.

## Risks
All object summaries depend on private CoreFoundation memory layouts and pointer size. The bit-vector path can return false for unsupported classes, missing runtime descriptors, failed memory reads, or zero-byte reads. The 1024-byte cap prevents excessive reads but truncates large bit vectors without an explicit truncation marker. `CFAbsoluteTime` uses local time and assumes POSIX epoch behavior.

## Test/build signals
Tests should cover valid and invalid CF object pointers, 32-bit and 64-bit target layouts, pluralization for one versus many items, bit vectors with partial final bytes, and large bit vectors. Build signal is successful `lldbPluginObjCLanguage` compilation; runtime signal is LLDB summaries matching CoreFoundation object counts and data.
