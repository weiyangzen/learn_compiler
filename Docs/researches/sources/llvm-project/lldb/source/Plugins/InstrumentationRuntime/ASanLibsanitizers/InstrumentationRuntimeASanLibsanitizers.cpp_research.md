# Research: sources/llvm-project/lldb/source/Plugins/InstrumentationRuntime/ASanLibsanitizers/InstrumentationRuntimeASanLibsanitizers.cpp

## Purpose
This file implements LLDB's AddressSanitizer runtime integration for the Libsanitizers runtime.

## Important APIs/data structures
`InstrumentationRuntimeASanLibsanitizers` registers as an instrumentation runtime plugin with type `eInstrumentationRuntimeTypeLibsanitizersAsan`. It matches `libsystem_sanitizers.dylib`, validates modules by finding `__asan_abi_init`, and uses `ReportRetriever` to set a report breakpoint on `sanitizers_address_on_report`.

## Control flow
`CreateInstance` allocates the runtime object for a process. Runtime discovery calls the regex and validation method. `Activate` asks `ReportRetriever::SetupBreakpoint` for the report breakpoint, installs `NotifyBreakpointHit`, records kind and ID, then marks the runtime active. `Deactivate` removes the breakpoint from the target.

## Dependencies
The file depends on LLDB breakpoint/module/plugin/symbol/process APIs, regular expressions, and the shared instrumentation runtime utility `ReportRetriever`.

## Integration points
It plugs into LLDB's instrumentation runtime registry under the `Libsanitizers-ASan` name and delegates stop/report handling to the same utility path as the clang ASan plugin.

## Risks
The library and symbol names are runtime ABI assumptions. Since it shares the `"address-sanitizer-report"` breakpoint kind with the ASan plugin, downstream consumers must use the runtime type if they need to distinguish implementations.

## Test/build signals
Build coverage comes from the plugin target. Runtime tests should verify detection of `libsystem_sanitizers.dylib`, `__asan_abi_init` validation, report breakpoint setup, callback delegation, and cleanup.
