# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSArray.cpp

## Purpose
This file implements LLDB summaries and synthetic children for Foundation array classes. It supports immutable, mutable, frozen, constant, single-object, empty, CoreFoundation-backed, and call stack array layouts across multiple Foundation versions.

## Important APIs/data structures
The main exported APIs are `NSArray_Additionals::GetAdditionalSummaries`, `NSArray_Additionals::GetAdditionalSynthetics`, `NSArraySummaryProvider`, and `NSArraySyntheticFrontEndCreator`. Key front ends include `NSArrayMSyntheticFrontEndBase`, `GenericNSArrayMSyntheticFrontEnd`, `GenericNSArrayISyntheticFrontEnd`, `NSArray0SyntheticFrontEnd`, and `NSArray1SyntheticFrontEnd`. Versioned layout namespaces include `Foundation1010`, `Foundation1428`, `Foundation1437`, `Foundation1300`, `Foundation1430`, `Foundation1436`, `ConstantArray`, and `CallStackArray`.

## Control flow
`NSArraySummaryProvider` validates the ObjC runtime descriptor, switches on class name, reads counts from class-specific offsets or helper functions, and falls back to additional summary callbacks. The synthetic creator converts non-pointer values to addresses, obtains the Apple runtime and class descriptor, and chooses a front end based on class name and Foundation version. Generic mutable front ends read a version-specific descriptor, compute circular-buffer offsets, and expose `id` children from object pointer arrays. Generic immutable front ends read inline or external list descriptors. Empty and single-object arrays have specialized fixed-count behavior.

## Dependencies
The file depends on `Cocoa.h`, Apple ObjC runtime Foundation versioning, Clang scratch type systems for Objective-C `id`, LLDB `FunctionCaller`, `ValueObjectConstResult`, process memory reads, `DataBufferHeap`, `Endian`, and `FormattersHelpers`.

## Integration points
The declarations live in `Cocoa.h`, and this source is compiled into `lldbPluginObjCLanguage`. `NSArray_Additionals` provides extension maps for class names outside the built-in set. Other formatters can rely on arrays displaying children as `[idx]` with `id`-typed values.

## Risks
Foundation private layout changes are the main risk, especially around version thresholds 1010, 1300, 1428, 1430, 1436, and 1437. Incorrect pointer-size descriptors can produce wrong counts or child addresses. The mutable array circular-buffer logic depends on valid `_offset`, `_size`, `_used`, and `_data` fields. Synthetic children are created from raw target addresses, so failed memory reads or unavailable scratch Clang types cause missing children.

## Test/build signals
Tests should cover each recognized class name, Foundation-version dispatch, 32-bit and 64-bit layouts, empty and single-object arrays, circular mutable arrays, constant arrays, additional callback registration, and invalid object memory. Build signal is successful ObjC plugin compilation; runtime signal is correct counts and indexed children in LLDB.
