# Research: sources/llvm-project/libcxx/modules/std.compat/cuchar.inc

## Purpose
`sources/llvm-project/libcxx/modules/std.compat/cuchar.inc` is a libc++ C++20 module fragment that exports Unicode character conversion functions for the `std.compat` module.

## Important APIs/Data Structures
- Exports C compatibility declarations from the global namespace using `_LIBCPP_USING_IF_EXISTS` so absent C library names do not break module construction.
- Observed exported names include `mbrtoc8`, `c8rtomb`, `mbrtoc16`, `c16rtomb`, `mbrtoc32`, `c32rtomb`.
- Total distinct `using` targets observed in this fragment: 6.
- Source comments identify standard clauses or groups such as: `===----------------------------------------------------------------------===//`; `===----------------------------------------------------------------------===//`; `Note the Standard does not mark these symbols optional, but libc++'s header`; `does. So this seems strictly not to be conforming.`; `mbstate_t is conditionally here, but always present in cwchar.cppm. To avoid`.

## Control Flow
- The generated module interface includes this `.inc` fragment; its top-level `export` block contributes declarations to the global module export block.
- Most lines are declarative `using` exports rather than runtime control flow.
- Feature-test and configuration preprocessor gates select newer or optional declarations before export.

## Dependencies
- Depends on the corresponding libc++ header having already declared each exported entity before this fragment is included into the generated module interface.
- Uses `_LIBCPP_USING_IF_EXISTS` for conditional platform/header availability where appropriate.
- Important conditions: `#if _LIBCPP_HAS_C8RTOMB_MBRTOC8`.

## Integration Points
- Listed in `sources/llvm-project/libcxx/modules/CMakeLists.txt` as part of `LIBCXX_MODULE_STD_COMPAT_SOURCES`.
- Copied into the generated module directory and included by the generated module interface unit during `generate-cxx-modules`.

## Risks
- Export drift is the main risk: adding, removing, or renaming a header declaration without updating this fragment changes module/header parity.
- Incorrect feature guards can export names in language modes or platform configurations where the declarations do not exist.
- Because std.compat intentionally re-exports global C names, namespace and macro interactions with platform C headers are especially sensitive.

## Test/Build Signals
- Build signal: `generate-cxx-modules` should copy this fragment and the generated module interface should compile when it includes it.
- Test signal: importing `std.compat` should make the listed `cuchar` facilities reachable in the expected namespace and language mode.
