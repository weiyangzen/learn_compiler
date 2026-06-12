# Research: sources/llvm-project/compiler-rt/lib/asan/asan_win_common_runtime_thunk.cpp

## Purpose
`asan_win_common_runtime_thunk.cpp` defines code that must be linked into Windows application modules so they can interact correctly with the ASan DLL runtime beyond what a normal import library can express.

## Important APIs/Data Structures
- Weak ASan interface aliases are registered through `asan_interface.inc` and `REGISTER_WEAK_FUNCTION`.
- Cloned module-local variables: `__asan_option_detect_stack_use_after_return` and `__asan_shadow_memory_dynamic_address`.
- Imported DLL query functions: `__asan_should_detect_stack_use_after_return()` and `__asan_get_shadow_memory_dynamic_address()`.
- Initializers are placed in `.CRT$XIB`, `.CRT$XLAB`, and `.CRT$XCAB`.
- Static-runtime builds call `__asan_initialize_static_thunk()`.

## Control Flow
Early CRT/TLS initializers call `asan_thunk_init()`, which copies ASan DLL option/shadow state into module-local globals and optionally initializes static thunk interception. Another initializer calls the imported `__asan_set_seh_filter()` late enough to restore ASan's SEH handler after CRT initialization.

## Dependencies
The file is compiled only under `SANITIZER_DYNAMIC_RUNTIME_THUNK` or `SANITIZER_STATIC_RUNTIME_THUNK`. It depends on Windows headers, common thunk header section declarations, sanitizer Windows definitions, and thunk interception helpers.

## Integration Points
- Instrumented modules link this thunk when using the ASan DLL runtime.
- `asan_win.cpp` provides the imported query and SEH setup functions.
- Static runtime thunk code contributes additional interceptor initialization through `__asan_initialize_static_thunk()`.

## Risks
- Initialization order is the core contract; cloned globals must be ready before constructors and instrumented code read them.
- Variable cloning works because the values are constant after initialization; future mutable interface variables would need a different strategy.
- Optimizers can discard section callbacks unless `WIN_FORCE_LINK` keeps them alive.

## Test/Build Signals
- Windows DLL-runtime tests should verify constructors see initialized shadow and stack-use-after-return globals.
- `/MD` and `/MT` module builds should both retain CRT section callbacks.
- SEH tests should confirm ASan's filter is installed after CRT startup in each instrumented module.
