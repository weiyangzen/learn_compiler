# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/CPPLanguageRuntime.cpp

## Purpose
Implements LLDB's C++ language runtime plugin, including plugin registration, allowed runtime variables, libc++ frame hiding, `std::function` step-through support, Itanium-backed dynamic type and vtable queries, runtime thunk detection, exception breakpoints, and exception-object recovery.

## Important APIs and Data Structures
Key elements are `CPPLanguageRuntime::ID`, `LibCXXFrameRecognizer`, `LibCppStdFunctionCallableInfo`, `LibCppStdFunctionCallableCase`, `CallableLookupCache`, `m_cxx_exception_bp_sp`, and `m_itanium_runtime`. Public APIs implemented here include `FindLibCppStdFunctionCallableInfo`, `GetStepThroughTrampolinePlan`, `CouldHaveDynamicValue`, `GetDynamicTypeAndAddress`, `FixUpDynamicType`, exception breakpoint management, and plugin lifecycle methods.

## Control flow
Construction installs a libc++ frame recognizer and the verbose trap recognizer on the target. `FindLibCppStdFunctionCallableInfo` walks the libc++ `std::function` storage layout, reads the `__f_` pointer, resolves a vtable and possible callable pointer, classifies lambda/callable/free/member cases, and caches lookups by callable name. `GetStepThroughTrampolinePlan` recognizes `std::__1::function<...>` frames and either runs directly to the wrapped callable or keeps stepping in the current function range. Dynamic type requests are delegated to `ItaniumABIRuntime`.

## Dependencies
The file depends on process memory reads, ABI address fixing, target symbol resolution, stack frame recognizers, thread plans, breakpoint resolvers, search filters, and Itanium ABI support.

## Integration points
It registers as `cpp-language-runtime` and exposes a `language cplusplus` command through `CommandObjectCPlusPlus`. It integrates with LLDB stepping, backtrace presentation, dynamic values, exception handling, and expression runtime variables such as `this`, `__promise`, and `__coro_frame`.

## Risks
`std::function` discovery is tied to libc++ implementation names and layout, especially `std::__1::__function::__func`. Callable object overloads are explicitly not fully supported. Dynamic type behavior assumes Itanium ABI vtable conventions. Exception stop attribution assumes the internal breakpoint still exists when queried.

## Test/Build Signals
Tests should exercise libc++ frame hiding, stepping into lambdas and free/member functions wrapped by `std::function`, C++ dynamic values through vtables, C++ exception breakpoint set/clear/explain behavior, and exception object retrieval. Build signal is the C++ runtime plugin target.
