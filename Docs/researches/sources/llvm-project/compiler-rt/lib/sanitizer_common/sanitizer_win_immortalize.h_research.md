# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win_immortalize.h

## Purpose
`sanitizer_win_immortalize.h` provides a Windows-safe pattern for lazily constructing global objects whose destructors never run, even before CRT initialization is complete.

## Important APIs/Data Structures
It defines `immortalize_impl<Ty>()`, `immortalize_impl<Ty, Arg>()`, `immortalize<Ty>()`, and `immortalize<Ty, Arg>(Arg)`. It also declares minimal `INIT_ONCE` and `InitOnceExecuteOnce` types when Windows headers have not been included.

## Control Flow
A function-local static `INIT_ONCE` guards placement construction into aligned static storage. `InitOnceExecuteOnce()` invokes the typed callback exactly once and later calls return a reference to the stored object.

## Dependencies
The header is Windows-gated and depends on `sanitizer_win_defs.h`, placement new being included by the including translation unit, and the Windows one-time initialization API.

## Integration Points
It is used by Windows interception infrastructure to host maps and other global state safely during loader-lock and pre-CRT phases.

## Risks
The object destructor is intentionally skipped, so this must only be used for process-lifetime state. The argument overload passes the address of a local argument into the initializer and relies on synchronous `InitOnceExecuteOnce()` behavior. Including placement-new support is a caller responsibility.

## Test/Build Signals
Build signals are successful use without including full Windows headers. Runtime signals include one-time construction under concurrent calls and no destructor-order crashes during process shutdown.
