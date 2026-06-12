# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win_interception.cpp

## Purpose
`sanitizer_win_interception.cpp` exports Windows DLL-side helpers that let statically linked application thunks override local functions and register user-provided weak functions with the sanitizer runtime.

## Important APIs/Data Structures
Exported C APIs are `__sanitizer_override_function()`, `__sanitizer_override_function_by_addr()`, and `__sanitizer_register_weak_function()`. Internal support includes `GetSanitizerDllExport()`, `WeakCallbackList`, `WeakCallbackMap`, `GetWeakCallbackMap()`, `AddRegisterWeakFunctionCallback()`, and `RunWeakFunctionCallbacks()`.

## Control Flow
Override requests resolve an exported sanitizer function from `__ImageBase`, then use `__interception::OverrideFunction()` to redirect a target. Weak registration redirects the sanitizer export to the user function and then runs callbacks registered for that export address.

## Dependencies
The file is Windows-gated and depends on the interception library, address hash map, sanitizer allocation/checking helpers, placement new, immortalized storage, and `sanitizer_win_interception.h`.

## Integration Points
It is the DLL counterpart to thunk interception sections in application modules. ASan and other runtimes use it to make statically linked startup code cooperate with a shared sanitizer DLL.

## Risks
Failures are fatal via `CHECK`, so missing exports or failed patching abort initialization. The callback path relies on being called under loader-lock conditions for thread-safety. Incorrect source/target address order would patch the wrong function.

## Test/Build Signals
Build signals are exported symbols in Windows sanitizer DLLs. Runtime signals include thunk initialization successfully replacing local CRT functions, weak callbacks firing after registration, and no duplicate or missing callback map entries.
