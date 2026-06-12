# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BitwisePointerCastCheck.cpp

Purpose
- Implements `bugprone-bitwise-pointer-cast`, warning on pointer-to-pointer reinterpretation performed through `std::bit_cast` or `memcpy`.

Important APIs/data structures
- Uses AST matchers for `std::bit_cast` template arguments and `::memcpy` calls where both first arguments are double-pointer shaped.
- Uses `refersToType(qualType(isAnyPointer()))` for `bit_cast` template argument checks.
- Binds matches as `bit_cast` or `memcpy` and diagnoses based on which binding exists.

Control flow
- `registerMatchers()` adds the `std::bit_cast` matcher only for C++20 mode, because that API is C++20.
- It always registers the `memcpy` matcher for C++ language modes supported by the header.
- `check()` emits a source-range-highlighted warning at the matched call begin location.

Dependencies
- Depends on AST matcher APIs and the language options queried through `getLangOpts()`.
- Does not inspect semantic aliasing details beyond type shape and callee identity.

Integration points
- Registered as `bugprone-bitwise-pointer-cast` in the bugprone module and compiled by `CMakeLists.txt`.
- Header restricts the check to C++.

Risks
- The `memcpy` matcher uses argument type shape, not size argument or destination/source direction, so tests should guard against false positives on unrelated double-pointer copies.
- `std::bit_cast` matching depends on fully qualified declaration names and template argument availability.

Test/build signals
- Tests should cover C++20 `std::bit_cast<T*>(U*)`, older language modes, `memcpy` pointer punning, non-pointer bit_casts, and ordinary pointer variable copies.
