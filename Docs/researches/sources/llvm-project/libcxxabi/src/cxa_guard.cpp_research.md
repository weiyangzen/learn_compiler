# Research: sources/llvm-project/libcxxabi/src/cxa_guard.cpp

## Purpose
Exports the C++ ABI guard functions used by compiler-generated code for thread-safe initialization of function-local static variables.

## Important APIs/Data Structures
Selects `guard_type` as `uint32_t` for ARM-style guard ABI or `uint64_t` otherwise. Exports `__cxa_guard_acquire`, `__cxa_guard_release`, and `__cxa_guard_abort`.

## Control Flow
Each exported function constructs `SelectedImplementation` from the raw guard object and delegates to `cxa_guard_acquire`, `cxa_guard_release`, or `cxa_guard_abort`. Acquire returns an integer indicating whether caller should perform initialization.

## Dependencies
Includes `__cxxabi_config.h`, `cxxabi.h`, defines `BUILDING_CXA_GUARD`, and includes `cxa_guard_impl.h`.

## Integration Points
Compiler-generated local-static code calls these functions around initialization. Public declarations are in `cxxabi.h`.

## Risks
The implementation must avoid external calls that might recursively trigger local-static initialization. Correct raw guard width must match compiler ABI expectations.

## Test/Build Signals
Local-static tests validate one-time initialization, abort retry, recursive initialization detection, and threaded waiting behavior.
