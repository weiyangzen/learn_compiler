# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCRuntime.h

## Purpose
Declares the abstract shared base for Apple's Objective-C language runtimes.

## Important APIs and Data Structures
`AppleObjCRuntime` derives from `ObjCLanguageRuntime` and declares shared object description, dynamic value, module detection, library reading, trampoline stepping, module-load handling, exception breakpoint, exception object, exception backtrace, Foundation version, CFBoolean, and tagged-pointer hooks. Protected helpers include runtime version detection, Objective-C library scanning, print-function lookup, and dynamic literal/indexing capability calculation. State tracks print-function address, loaded runtime flag, trampoline handler, exception breakpoint, weak Objective-C module, print-object function caller, and Foundation major version.

## Control flow
Concrete runtimes call the protected constructor and inherit shared behaviors. Static `Initialize`/`Terminate` initialize or tear down both v1 and v2 runtime plugins. Virtual hooks let subclasses provide dynamic typing, tagged pointer behavior, CFBoolean globals, and runtime-specific declaration vendors.

## Dependencies
The header depends on Apple Objective-C trampoline/thread-plan helpers, `LanguageRuntime`, `ObjCLanguageRuntime`, and LLDB process/module/breakpoint/value abstractions.

## Integration points
This base is used by `AppleObjCRuntimeV1` and `AppleObjCRuntimeV2`. It is the common bridge from Apple's Objective-C runtime to LLDB object descriptions, stepping, exception handling, and dynamic type infrastructure.

## Risks
The base class has no `CreateInstance` because concrete runtime version selection is delegated to subclasses. Shared state is tied to a process and target module list; subclasses must keep cache invalidation and module-load handling consistent.

## Test/Build Signals
Compile coverage comes from Apple Objective-C runtime plugins. Tests should exercise shared behavior through both v1/v2 where possible: object descriptions, library detection, exception breakpoint flow, and module-load updates.
