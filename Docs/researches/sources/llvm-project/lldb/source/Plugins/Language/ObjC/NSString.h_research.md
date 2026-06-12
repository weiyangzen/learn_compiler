# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSString.h

## Purpose
This header declares NSString-family summary providers and the extension registry for additional string-like classes in the LLDB Objective-C language plugin.

## Important APIs/data structures
It declares `NSStringSummaryProvider`, `NSTaggedString_SummaryProvider`, `NSIndirectTaggedString_SummaryProvider`, `NSAttributedStringSummaryProvider`, and `NSMutableAttributedStringSummaryProvider`. `NSString_Additionals` exposes a map from `ConstString` class names to summary callbacks.

## Control flow
The header contains declarations only. Runtime string decoding and additional-map access are implemented in `NSString.cpp`.

## Dependencies
It depends on LLDB type summary APIs, `Stream`, `ValueObject`, and `ObjCLanguageRuntime` for tagged string descriptor access. The additions registry uses LLDB formatter callback types and C++ maps through included dependencies.

## Integration points
Other ObjC formatter implementations include this header to reuse string summaries for fields embedded in higher-level objects. Formatter registration includes it to register NSString and attributed string callbacks.

## Risks
Declaration drift with `NSString.cpp` would cause build or link errors. Since many other formatters depend on this header, signature changes have broad impact. The additions map is mutable global state and should be managed carefully by registration code.

## Test/build signals
Build signal is successful inclusion and linking with `NSString.cpp`. Runtime validation is provided by NSString summary tests and by higher-level formatters that delegate to these providers.
