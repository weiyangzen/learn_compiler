# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win_thunk_interception.cpp

## Purpose
`sanitizer_win_thunk_interception.cpp` implements application-module thunk initialization for sanitizer static or dynamic runtime thunks on Windows.

## Important APIs/Data Structures
It defines `__sanitizer::override_function()`, `__sanitizer::register_weak()`, `__sanitizer::initialize_thunks()`, exported `__sanitizer_thunk_init()`, and CRT/TLS callback pointers placed into special sections.

## Control Flow
At early CRT initialization and DLL process attach, `__sanitizer_thunk_init()` runs once, iterates function pointers in `.INTR` and `.WEAK` section ranges, and calls each thunk to register function interception or weak-function replacement with the sanitizer DLL.

## Dependencies
The file is compiled only for `SANITIZER_STATIC_RUNTIME_THUNK` or `SANITIZER_DYNAMIC_RUNTIME_THUNK` and depends on `sanitizer_win_thunk_interception.h`, `sanitizer_common_interface.inc`, Windows section allocation pragmas, and imported DLL helper functions.

## Integration Points
It lets application modules participate in sanitizer DLL interception before user global constructors run, covering local CRT functions and weak sanitizer interfaces that cannot be expressed through a normal import library.

## Risks
Initialization order is critical; missed early calls can produce false negatives in startup code. The single static flag is expected to be called by one thread. Section boundary symbols and section names must match the macros in the header.

## Test/Build Signals
Build signals include thunk object creation with `.INTR`, `.WEAK`, and `.CRT` section records. Runtime signals include `__sanitizer_thunk_init()` returning zero, thunks executing before constructors, and abort-free override/registration.
