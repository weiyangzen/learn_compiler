# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win_thunk_interception.h

## Purpose
Declares imported sanitizer interception exports and defines the macros used by Windows thunk objects to register intercepted and weak functions into dedicated linker sections.

## Important APIs/Data Structures
- Imported DLL APIs: `__sanitizer_override_function`, `__sanitizer_override_function_by_addr`, `__sanitizer_register_weak_function`.
- `using sanitizer_thunk = int (*)();`
- Helpers: `override_function`, `register_weak`, `initialize_thunks`.
- Registration macros: `INTERCEPT_LIBRARY_FUNCTION`, `REGISTER_WEAK_FUNCTION`, plus Clang-specific address helpers.

## Control Flow
The macros emit tiny registration functions and place their pointers into `.INTR$M` or `.WEAK$M`. At startup, the thunk initializer from the companion `.cpp` scans these sections and executes each registration function, which in turn calls into the sanitizer DLL.

## Dependencies
Depends on sanitizer internal definitions, Windows weak-symbol/export macros, and compiler/linker support for section allocation pragmas.

## Integration Points
Included by Windows sanitizer thunk code and by components that need to delegate local libc or weak hook calls into the shared sanitizer runtime.

## Risks
Macro misuse can create signature mismatches or incorrect section registration. The weak-registration macro relies on comparing function entry addresses and has compiler-specific branches for Clang vs other toolchains.

## Test/Build Signals
Signals are primarily link/load-time: successful section emission, thunk initialization, and runtime interception of registered functions. Dynamic/static Windows sanitizer packaging tests would exercise this path.
