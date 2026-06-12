# Research: sources/llvm-project/libcxx/modules/std.compat/cstddef.inc

## Purpose
`sources/llvm-project/libcxx/modules/std.compat/cstddef.inc` is a libc++ C++20 module fragment that exports core Cstddef types and constants for the `std.compat` module.

## Important APIs/Data Structures
- Exports C compatibility declarations from the global namespace using `_LIBCPP_USING_IF_EXISTS` so absent C library names do not break module construction.
- Observed exported names include `max_align_t`, `nullptr_t`, `ptrdiff_t`, `size_t`.
- Total distinct `using` targets observed in this fragment: 4.
- Source comments identify standard clauses or groups such as: `===----------------------------------------------------------------------===//`; `===----------------------------------------------------------------------===//`; `[support.c.headers]/1`; `...  placed within the global namespace scope, except for ... the`; `declaration of std::byte ([cstddef.syn]), and the functions and`.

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
- Test signal: importing `std.compat` should make the listed `cstddef` facilities reachable in the expected namespace and language mode.
