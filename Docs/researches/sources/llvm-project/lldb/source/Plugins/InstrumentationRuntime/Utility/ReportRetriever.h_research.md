# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/Utility/ReportRetriever.h

## Purpose
This header declares `ReportRetriever`, a small static helper class for sanitizer report handling. It exposes the breakpoint callback and breakpoint setup APIs while keeping ASan report retrieval and description formatting private.

## Important APIs and Data Structures
Public APIs are `NotifyBreakpointHit(lldb::ProcessSP, StoppointCallbackContext *, user_id_t, user_id_t)` and `SetupBreakpoint(lldb::ModuleSP, lldb::ProcessSP, ConstString)`. Private APIs are `RetrieveReportData(const lldb::ProcessSP)` and `FormatDescription(StructuredData::ObjectSP)`.

The declaration uses LLDB smart pointer types for `ProcessSP` and `ModuleSP`, `ConstString` for symbol names, `Breakpoint *` for created breakpoints, and `StructuredData::ObjectSP` for report payloads.

## Control flow
The class is purely static and has no state. A sanitizer plugin can call `SetupBreakpoint` to create an internal breakpoint on a runtime symbol, then use `NotifyBreakpointHit` as the callback path for retrieving and attaching report stop data.

## Dependencies
The header includes `lldb/Target/Process.h`, which provides process and many transitively needed LLDB declarations. It also references `StoppointCallbackContext`, `Breakpoint`, `ConstString`, and `StructuredData`.

## Integration points
`ReportRetriever` integrates with LLDB breakpoint callbacks and instrumentation runtime stop information. It is intended as a reusable utility for plugins whose report ABI matches ASan's runtime API.

## Risks
The header has no explicit include guard before its first include, though the guard covers declarations. It also relies on transitive declarations for several referenced types, which can make include-order dependencies fragile. Since all APIs are static, future stateful report retrieval would require changing the class shape.

## Test/Build Signals
Build signals are successful inclusion by the utility implementation and any sanitizer plugins using the helper. Tests should indirectly exercise callback invocation, stop-info creation, and breakpoint setup against an ASan runtime.
