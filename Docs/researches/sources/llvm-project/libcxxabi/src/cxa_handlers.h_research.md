# Research: sources/llvm-project/libcxxabi/src/cxa_handlers.h

## Purpose
Declares internal handler execution helpers and ABI-visible handler pointer globals.

## Important APIs/Data Structures
Declares hidden `std::__unexpected(unexpected_handler)` and `std::__terminate(terminate_handler) noexcept`. Declares data-visible extern pointers `__cxa_terminate_handler`, `__cxa_unexpected_handler`, and `__cxa_new_handler`.

## Control Flow
No executable flow is present. Comments document a possible future migration of the handler symbols to atomic variables without ABI impact.

## Dependencies
Includes `__cxxabi_config.h` and `<exception>` for handler types.

## Integration Points
Used by `cxa_default_handlers.cpp`, `cxa_handlers.cpp`, and `cxa_exception.cpp` to share handler state between thrown exceptions and standard APIs.

## Risks
The extern declarations use function-pointer-compatible forms and visibility annotations; ABI symbol type or visibility changes would affect downstream binaries.

## Test/Build Signals
Link success for handler globals and runtime handler setter/getter tests are the main signals.
