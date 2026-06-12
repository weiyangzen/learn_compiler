# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSURL.py

## Purpose
This script provides LLDB summaries for Cocoa `NSURL` instances. It extracts URL text from known `NSURL` layouts and falls back to safer unknown-provider behavior when the runtime class cannot be mapped.

## Important APIs and Data Structures
`NSURLKnown_SummaryProvider` stores the target `SBValue`, runtime parameters, text/base offsets, and child fields. `NSURLUnknown_SummaryProvider` provides a fallback interface. Public functions are `GetSummary_Impl`, `NSURL_SummaryProvider`, and `__lldb_init_module`.

## Control Flow
The summary entry point calls `GetSummary_Impl`, which creates an Objective-C runtime helper, validates the object, reads class data, and selects a provider for known class names. The known provider adjusts offsets for pointer size, reads the URL text member, and uses `CFString` support to turn the backing string into display text. The final summary returns the extracted URL string or a failure placeholder.

## Dependencies
The file imports `lldb`, `ctypes`, `lldb.runtime.objc.objc_runtime`, `lldb.formatters.metrics`, `CFString`, and `lldb.formatters.Logger`. It depends on LLDB `SBValue` memory access, CoreFoundation string decoding, and Objective-C runtime class inspection.

## Integration Points
`__lldb_init_module` registers the provider as an LLDB type summary for URL objects. It integrates with the Cocoa formatter package and shares metric/logging behavior with other formatters.

## Risks
The formatter assumes private `NSURL` storage offsets and class names. OS changes can silently break extraction. Reading a malformed object can fail if runtime validation misses an invalid pointer. URL strings may be nil, encoded, or backed by unexpected string subclasses.

## Test/Build Signals
Validation should import the script in LLDB and inspect file URLs, HTTP URLs, relative URLs, nil values, and subclassed URLs. A Python compile check catches syntax issues; a formatter smoke test should confirm summaries do not throw for invalid or optimized-out values.
