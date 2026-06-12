# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSException.cpp

## Purpose
This file implements LLDB summary and synthetic child support for `NSException` and CF-backed exception classes. It summarizes the exception reason and exposes name, reason, userInfo, and reserved fields.

## Important APIs/data structures
The exported functions are `NSException_SummaryProvider` and `NSExceptionSyntheticFrontEndCreator`. The shared helper `ExtractFields` reads the four pointer fields and creates value objects for `name`, `reason`, `userInfo`, and `reserved`. The local `NSExceptionSyntheticFrontEnd` exposes four children with name-based lookup.

## Control flow
`ExtractFields` derives the object pointer from a value or base-class parent, reads four pointer-sized fields at offsets `1..4 * ptr_size`, wraps them as void-pointer value objects, and either creates children owned by the backend or standalone values depending on caller needs. The summary provider extracts only `reason` and delegates to `NSStringSummaryProvider`. The synthetic front end refreshes all four fields on `Update` and returns them by index or name. The creator accepts `NSException`, `NSCFException`, and `__NSCFException`.

## Dependencies
The implementation depends on `Cocoa.h`, `NSString.h`, ObjC runtime descriptors, Clang scratch type systems, LLDB process memory reads, `InferiorSizedWord`, `DataBufferHeap`, `Endian`, `ValueObjectConstResult`, and LLVM error helpers.

## Integration points
The formatter declarations are in `Cocoa.h`. The reason summary composes with the NSString formatter, and the `userInfo` child composes with dictionary formatters when expanded. The creator integrates with LLDB's synthetic child factory for ObjC exception classes.

## Risks
The formatter assumes the private field order `name`, `reason`, `userInfo`, `reserved` after `isa`. It returns false on any field read failure, so one corrupt field disables the whole synthetic refresh. It creates void-pointer typed children rather than strongly typed NSString/NSDictionary pointers. Class-name matching is exact.

## Test/build signals
Tests should cover summary reason extraction, four synthetic children, name lookup, base-class views, invalid field pointers, and supported class-name variants. Build signal is ObjC plugin compilation; runtime signal is expandable exceptions in LLDB with correct reason summaries.
