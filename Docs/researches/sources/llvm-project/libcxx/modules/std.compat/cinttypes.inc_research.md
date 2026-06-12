# Research: sources/llvm-project/libcxx/modules/std.compat/cinttypes.inc

## Purpose
`sources/llvm-project/libcxx/modules/std.compat/cinttypes.inc` is a libc++ C++20 module fragment that exports integer formatting and conversion facilities for the `std.compat` module.

## Important APIs/Data Structures
- Exports C compatibility declarations from the global namespace using `_LIBCPP_USING_IF_EXISTS` so absent C library names do not break module construction.
- Observed exported names include `imaxdiv_t`, `imaxabs`, `imaxdiv`, `strtoimax`, `strtoumax`, `wcstoimax`, `wcstoumax`.
- Total distinct `using` targets observed in this fragment: 7.
- Source comments identify standard clauses or groups such as: `===----------------------------------------------------------------------===//`; `===----------------------------------------------------------------------===//`; `abs is conditionally here, but always present in cmath.cppm. To avoid`; `conflicing declarations omit the using here.`; `div is conditionally here, but always present in cstdlib.cppm. To avoid`.

## Control Flow
- The generated module interface includes this `.inc` fragment; its top-level `export` block contributes declarations to the global module export block.
- Most lines are declarative `using` exports rather than runtime control flow.

## Dependencies
- Depends on the corresponding libc++ header having already declared each exported entity before this fragment is included into the generated module interface.
- Uses `_LIBCPP_USING_IF_EXISTS` for conditional platform/header availability where appropriate.

## Integration Points
- Listed in `sources/llvm-project/libcxx/modules/CMakeLists.txt` as part of `LIBCXX_MODULE_STD_COMPAT_SOURCES`.
- Copied into the generated module directory and included by the generated module interface unit during `generate-cxx-modules`.

## Risks
- Export drift is the main risk: adding, removing, or renaming a header declaration without updating this fragment changes module/header parity.
- Incorrect feature guards can export names in language modes or platform configurations where the declarations do not exist.
- Because std.compat intentionally re-exports global C names, namespace and macro interactions with platform C headers are especially sensitive.

## Test/Build Signals
- Build signal: `generate-cxx-modules` should copy this fragment and the generated module interface should compile when it includes it.
- Test signal: importing `std.compat` should make the listed `cinttypes` facilities reachable in the expected namespace and language mode.
