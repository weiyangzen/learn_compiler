# Research: sources/llvm-project/libcxx/src/include/overridable_function.h

## Purpose
This header defines the internal mechanism used by libc++ to mark weak overridable functions and later detect whether a function pointer still refers to libc++'s default definition or to a user override.

## Important APIs and Data Structures
The key outputs are `_LIBCPP_CAN_DETECT_OVERRIDDEN_FUNCTION`, `OVERRIDABLE_FUNCTION`, and template `__is_function_overridden<T, T* _Func>()`. Mach-O uses section `__TEXT,__lcxx_override`; ELF uses section `__lcxx_override`. Unsupported platforms define detection as unavailable and make `OVERRIDABLE_FUNCTION` a weak function attribute only.

## Control Flow
On Mach-O, the checker reads linker-provided section start/end symbols via `section$start$...` and `section$end$...`. On ELF, it reads `__start___lcxx_override` and `__stop___lcxx_override`. It casts section bounds and the function pointer to `uintptr_t`, strips pointer authentication where needed, and reports overridden when the function address lies outside the special section.

## Dependencies
The header depends on libc++ config, `<cstdint>`, object-format macros, GNU attributes, linker-provided section symbols, and optionally `<ptrauth.h>` when pointer-authenticated calls are enabled.

## Integration Points
This mechanism is intended only inside the libc++ built library, typically for weak functions such as allocation hooks. Functions that should be detectable must be defined with `OVERRIDABLE_FUNCTION`; detection sites instantiate `__is_function_overridden` with the original function symbol.

## Risks
The technique relies on object-file and linker behavior, so it is limited to supported Mach-O and ELF environments and excludes NVPTX. It must not be used from installed headers in user programs because that would create or depend on special sections in user objects. Pointer authentication handling must avoid stripping and re-signing function pointers incorrectly.

## Test and Build Signals
Tests should include supported Mach-O and ELF builds with no override and with a user-provided override, verifying both detection outcomes. Unsupported platforms should compile with `_LIBCPP_CAN_DETECT_OVERRIDDEN_FUNCTION == 0`. Pointer-authenticated Darwin targets need a build/run check for address stripping.
