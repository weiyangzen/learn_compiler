# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/Cocoa.h

## Purpose
This header declares the primary Cocoa and ObjC formatter entry points used by the LLDB Objective-C language plugin. It centralizes summary and synthetic child provider signatures for common Foundation and ObjC runtime types.

## Important APIs/data structures
It declares summary providers for `NSIndexSet`, `NSArray`, `NSData`, `NSNumber`, `NSDecimalNumber`, `NSNotification`, `NSTimeZone`, `NSMachPort`, `NSDate`, `NSBundle`, `NSURL`, ObjC classes, ObjC booleans, selectors, `NSError`, and `NSException`. It declares synthetic front-end creators for `NSArray`, `NSIndexPath`, ObjC classes, `NSError`, and `NSException`. `NSArray_Additionals` exposes maps for additional summary and synthetic callbacks keyed by `ConstString`.

## Control flow
The header contains declarations only. Template providers `NSDataSummaryProvider<needs_at>` and `ObjCSELSummaryProvider<is_sel_ptr>` have extern template declarations for their supported instantiations.

## Dependencies
It depends on LLDB type summary and synthetic formatter APIs, `Stream`, `ValueObject`, and `ObjCLanguageRuntime`. It also relies on C++ `std::map` through included formatter headers or transitive includes for the additions registry.

## Integration points
Formatter registration code includes this header to register Cocoa summaries and synthetic providers. Implementation is split across `Cocoa.cpp`, `NSArray.cpp`, `NSError.cpp`, `NSException.cpp`, and `NSIndexPath.cpp`. `NSArray_Additionals` allows other plugin code to extend handling for additional NSArray-like class names.

## Risks
Declaration and definition mismatches would create link or registration failures. Because this header is a shared interface, broad changes can ripple through many ObjC formatter files. The additions maps expose mutable global registries, so registration order and duplicate keys matter.

## Test/build signals
Compilation of all ObjC formatter files validates the declarations. Runtime tests should confirm that registered providers resolve to the implementations declared here and that additional NSArray formatter registration works.
