# Research: sources/llvm-project/libcxx/include/__exception/terminate.h

## Purpose
This minimal header declares the standard termination function without pulling in the full exception operation surface.

## Important APIs/Data Structures
The only API is exported `[[noreturn]] void std::terminate() noexcept`.

## Control Flow
There is no runtime implementation here. The header sets up config/system-header handling and declares the symbol inside libc++'s unversioned namespace and explicit ABI annotation region.

## Dependencies
It depends only on `<__config>`.

## Integration Points
Low-level headers can include this when they need `terminate()` but not `exception_ptr`, handler functions, or removed exception APIs.

## Risks
The declaration attributes must match the out-of-line implementation exactly. Namespace and ABI annotations are important because `terminate` is a stable standard ABI function.

## Test/Build Signals
Tests should verify standalone inclusion, `noexcept` and noreturn properties where observable by compile checks, and successful linkage against the library implementation.
