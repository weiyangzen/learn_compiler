# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win_thunk_interception.h

## Purpose
`sanitizer_win_thunk_interception.h` declares imported sanitizer DLL interception helpers and macros for placing local thunk callbacks into Windows linker sections.

## Important APIs/Data Structures
It declares `__sanitizer_override_function()`, `__sanitizer_override_function_by_addr()`, `__sanitizer_register_weak_function()`, `sanitizer_thunk`, `override_function()`, `register_weak()`, `initialize_thunks()`, `INTERCEPT_LIBRARY_FUNCTION()`, and `REGISTER_WEAK_FUNCTION()`.

## Control Flow
`INTERCEPT_LIBRARY_FUNCTION()` creates a callback in `.INTR$M` that asks the DLL to replace a local function. `REGISTER_WEAK_FUNCTION()` creates a callback in `.WEAK$M` that checks whether the local weak symbol differs from the DLL default and registers it if so.

## Dependencies
The header depends on `stdint.h`, sanitizer internal definitions, Windows weak/export macros from `sanitizer_win_defs.h` via included context, and compiler support for `__declspec(allocate)` and `__pragma(section)`.

## Integration Points
It is included by thunk objects and sanitizer interface expansion so modules can declare interception and weak-registration work declaratively.

## Risks
The macros depend on symbol decoration, `WEAK_EXPORT_NAME`, and function-start address behavior. Clang and MSVC use different ways to identify the function start. Incorrect section names or missing thunk initialization leaves callbacks unexecuted.

## Test/Build Signals
Build signals are generated section entries and import references to sanitizer DLL helpers. Runtime signals are local functions being overridden and user weak definitions replacing sanitizer defaults.
