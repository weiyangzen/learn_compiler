# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCRuntime.cpp

## Purpose
Implements shared behavior for Apple's Objective-C runtimes, including runtime family initialization, object descriptions, Objective-C library discovery, trampoline stepping, exception breakpoints, Foundation version discovery, dynamic type fixups, Objective-C exception object extraction, and exception backtrace history thread construction.

## Important APIs and Data Structures
Key methods include `Initialize`, `Terminate`, `GetObjectDescription`, `GetObjCModule`, `GetPrintForDebuggerAddr`, `CouldHaveDynamicValue`, `FixUpDynamicType`, `AppleIsModuleObjCLibrary`, `GetFoundationVersion`, `ReadObjCLibrary`, `GetStepThroughTrampolinePlan`, `GetObjCVersion`, exception breakpoint methods, `GetExceptionObjectForThread`, `GetBacktraceThreadFromException`, and `ModulesDidLoad`. Important state includes `m_read_objc_library`, `m_objc_trampoline_handler_up`, `m_objc_exception_bp_sp`, `m_objc_module_wp`, `m_print_object_caller_up`, and cached Foundation major version.

## Control flow
Construction scans already loaded modules for `libobjc.A.dylib`. Object description resolves `_NSPrintForDebugger` or `_CFPrintForDebugger`, builds or reuses a `FunctionCaller`, executes it, and reads the returned C string. Runtime version detection checks Apple targets and distinguishes v1 by the `__OBJC` section. Exception object extraction delegates to the C++ runtime to obtain a current exception pointer, then verifies the class hierarchy contains `NSException`.

## Dependencies
The file depends on LLDB modules, targets, process memory, breakpoints, function callers, Clang scratch type systems, Apple Objective-C trampoline support, C++ language runtime exception recovery, NSString formatter support, and `HistoryThread`.

## Integration points
`AppleObjCRuntimeV1` and v2 inherit this shared behavior. The runtime integrates with LLDB module-load notifications, exception breakpoint creation, expression utility calls, Objective-C dispatch stepping, dynamic values, and exception backtrace display.

## Risks
Object descriptions require calling code in the debuggee and may fail without safe execution context or print functions. Exception recovery assumes Objective-C exceptions are represented through the C++ runtime path and that `reserved` contains `callStackReturnAddresses`. Module detection is Apple-specific and keyed to `libobjc.A.dylib`.

## Test/Build Signals
Tests should cover runtime version detection, module-load lazy library reading, `po`/object description behavior, Objective-C dispatch step-through, exception breakpoints, NSException extraction, and backtrace thread creation from captured return addresses.
