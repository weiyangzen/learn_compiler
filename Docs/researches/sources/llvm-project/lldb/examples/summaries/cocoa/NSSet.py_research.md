# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSSet.py

## Purpose
This LLDB formatter script summarizes Objective-C `NSSet` family objects in Cocoa debug sessions. It chooses a provider based on detected Objective-C runtime class names and reports object counts for CoreFoundation-backed, immutable, mutable, counted, and unknown set variants.

## Important APIs and Data Structures
The main provider classes are `NSCFSet_SummaryProvider`, `NSSetUnknown_SummaryProvider`, `NSSetI_SummaryProvider`, `NSSetM_SummaryProvider`, and `NSCountedSet_SummaryProvider`. Each keeps the original `SBValue`, Objective-C runtime parameters, architecture-adjusted offsets, and cached child fields. Public entry points are `NSSet_SummaryProvider`, `NSSet_SummaryProvider2`, `GetSummary_Impl`, and `__lldb_init_module`.

## Control Flow
`NSSet_SummaryProvider` asks `GetSummary_Impl` to build the right provider, calls `count()`, and formats the result. `GetSummary_Impl` constructs `ObjCRuntime`, rejects invalid objects, reads class metadata, then dispatches by class name such as `NSSet`, `NSMutableSet`, `__NSSetI`, `__NSSetM`, `__NSCFSet`, and `NSCountedSet`. Providers use `update()` to read storage fields and compute counts with architecture-specific offsets.

## Dependencies
The script imports `lldb`, `ctypes`, `lldb.runtime.objc.objc_runtime`, `lldb.formatters.metrics`, `CFBag`, and `lldb.formatters.Logger`. It depends on LLDB Python `SBValue` methods, Objective-C class metadata decoding, and Cocoa/CoreFoundation private layouts.

## Integration Points
`__lldb_init_module` registers summary commands with LLDB type categories. The script is part of the Cocoa formatter set and shares runtime detection with other files in `examples/summaries/cocoa`. `CFBag` handles CoreFoundation count extraction for bridged set implementations.

## Risks
The implementation relies on private Cocoa class names and object layouts that can change across OS releases and architectures. Invalid or tagged pointers must be handled carefully through `objc_runtime`; otherwise summary evaluation can trigger bad memory reads. Count truncation or wrong offsets would produce plausible but incorrect summaries.

## Test/Build Signals
Useful validation is an LLDB session against Objective-C programs containing empty and populated `NSSet`, `NSMutableSet`, `NSCountedSet`, and CoreFoundation-bridged sets on 32-bit and 64-bit layouts where available. Import-time Python syntax checks and formatter registration through `command script import` are the minimum build signals.
