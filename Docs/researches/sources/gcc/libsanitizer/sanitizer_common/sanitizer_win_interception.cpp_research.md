# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win_interception.cpp

## Purpose
Implements the Windows DLL export surface that lets sanitizer runtimes override local functions and register user-provided weak implementations when parts of the runtime are statically linked into application modules.

## Important APIs/Data Structures
- `GetSanitizerDllExport(...)`: resolves sanitizer DLL exports from `__ImageBase`.
- `WeakCallbackList` and `WeakCallbackMap`: process-global callback registry keyed by export address.
- `AddRegisterWeakFunctionCallback(...)` and internal `RunWeakFunctionCallbacks(...)`.
- Exported C APIs: `__sanitizer_override_function`, `__sanitizer_override_function_by_addr`, `__sanitizer_register_weak_function`.

## Control Flow
For override operations, the code resolves the sanitizer-exported function address and asks the interception library to patch the caller’s function pointer or code entry. For weak registration, it overrides the sanitizer default with the user function, then runs any callbacks registered for that export so interested sanitizer subsystems can react once the strong implementation is available. The callback map is immortalized to avoid destruction-order problems.

## Dependencies
Depends on the generic interception library, sanitizer hash maps, allocation helpers, reporting/checking utilities, placement new, and `sanitizer_win_immortalize.h`.

## Integration Points
This is the runtime half of the Windows thunk/weak-symbol story. Application thunks and statically linked runtime fragments call these exports to hand control to the central sanitizer DLL.

## Risks
Function override failures are fatal and can be sensitive to code layout, protection, and toolchain behavior. The weak callback list appends by mutating `next` in a simple linked structure; consumers rely on loader-lock-era registration for thread-safety, which the code documents explicitly.

## Test/Build Signals
Built only on Windows. Relevant signals are successful DLL export resolution, runtime override tests, and startup sequences where weak overrides become visible before sanitizer initialization completes.
