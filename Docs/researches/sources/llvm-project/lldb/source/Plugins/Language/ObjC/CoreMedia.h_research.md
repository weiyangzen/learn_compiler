# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CoreMedia.h

## Purpose
This header declares the CoreMedia formatter entry point for LLDB's Objective-C language plugin. Its current scope is the `CMTime` summary provider.

## Important APIs/data structures
The single declaration is `CMTimeSummaryProvider(ValueObject &, Stream &, const TypeSummaryOptions &)`, using the standard LLDB type summary callback signature.

## Control flow
The header has no executable control flow. It includes LLDB type summary, stream, and value object declarations and wraps the provider declaration in `lldb_private::formatters`.

## Dependencies
It depends on `lldb/DataFormatters/TypeSummary.h`, `lldb/Utility/Stream.h`, and `lldb/ValueObject/ValueObject.h`. Include guards protect it in the plugin build.

## Integration points
`CoreMedia.cpp` implements the provider, and `CMakeLists.txt` compiles it into `lldbPluginObjCLanguage`. Formatter registration can include this header to bind CoreMedia types to the summary.

## Risks
The header must remain synchronized with the implementation and formatter registration code. It does not expose synthetic children, only summary text.

## Test/build signals
Build validation catches signature or symbol mismatches. Runtime testing belongs to `CoreMedia.cpp` and should verify `CMTime` summary registration.
