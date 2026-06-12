# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSError.cpp

## Purpose
This file implements LLDB summary and synthetic child support for `NSError` and `__NSCFError`. It formats the error domain and code and exposes the `_userInfo` dictionary as a synthetic child.

## Important APIs/data structures
The exported functions are `NSError_SummaryProvider` and `NSErrorSyntheticFrontEndCreator`. The helper `DerefToNSErrorPointer` normalizes values, base-class views, pointers, and pointer-to-pointer cases to an NSError object address. The local `NSErrorSyntheticFrontEnd` exposes one child, `_userInfo`.

## Control flow
The summary provider dereferences to an object pointer, reads the code at `object + 2 * ptr_size`, reads the domain string pointer at `object + 3 * ptr_size`, creates a void-pointer value object for the domain, and delegates formatting to `NSStringSummaryProvider`. The synthetic front end reads `_userInfo` at `object + 4 * ptr_size`, creates an Objective-C `id` value object from raw pointer data, and returns it as the only child. The creator validates the ObjC runtime descriptor and only creates the front end for `NSError` and `__NSCFError`.

## Dependencies
The file depends on `Cocoa.h`, `NSString.h`, ObjC runtime descriptors, Clang scratch type systems, LLDB memory/data utilities, `InferiorSizedWord`, `ValueObjectConstResult`, and LLVM error helpers.

## Integration points
Declarations are in `Cocoa.h`. The summary composes with `NSStringSummaryProvider`, while the synthetic `_userInfo` child can be further formatted by NSDictionary providers. The creator is registered in the ObjC formatter category for NSError-like classes.

## Risks
The layout offsets are private and pointer-size-dependent. Pointer-to-pointer dereference is attempted without checking the final read error before returning, so invalid memory can propagate an invalid pointer. If domain string formatting fails, the summary falls back to `domain: nil`. Only exact class names `NSError` and `__NSCFError` get synthetic children.

## Test/build signals
Tests should cover direct values, base-class values, `NSError *`, `NSError **`, nil domains, valid string domains, userInfo child display, and invalid pointers. Build signal is ObjC plugin compilation; runtime signal is correct domain/code summary and `_userInfo` child.
