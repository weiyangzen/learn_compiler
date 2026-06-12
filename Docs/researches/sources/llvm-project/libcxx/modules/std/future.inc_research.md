# Research: sources/llvm-project/libcxx/modules/std/future.inc

## Purpose
`sources/llvm-project/libcxx/modules/std/future.inc` is a libc++ C++20 module fragment that exports future, promise, async, and shared-state synchronization for the primary `std` module.

## Important APIs/Data Structures
- Exports declarations from namespace `std` using `using std::...` declarations, with nested `std::ranges` exports where the header owns ranges customization points.
- Observed exported names include `future_errc`, `future_status`, `launch`, `operator`, `is_error_code_enum`, `make_error_code`, `make_error_condition`, `future_category`, `future_error`, `promise`, `swap`, `uses_allocator`, `future`, `shared_future`, `packaged_task`, `async`.
- Total distinct `using` targets observed in this fragment: 16.
- Source comments identify standard clauses or groups such as: `===----------------------------------------------------------------------===//`; `===----------------------------------------------------------------------===//`; `launch is a bitmask type.`; `[bitmask.types] specified operators`; `[futures.errors], error handling`.

## Control Flow
- The generated module interface includes this `.inc` fragment; its top-level `export` block contributes declarations to the `std` export namespace.
- Most lines are declarative `using` exports rather than runtime control flow.
- Feature-test and configuration preprocessor gates select newer or optional declarations before export.

## Dependencies
- Depends on the corresponding libc++ header having already declared each exported entity before this fragment is included into the generated module interface.
- Uses `_LIBCPP_USING_IF_EXISTS` for conditional platform/header availability where appropriate.
- Important conditions: `#if _LIBCPP_HAS_THREADS`.

## Integration Points
- Listed in `sources/llvm-project/libcxx/modules/CMakeLists.txt` as part of `LIBCXX_MODULE_STD_SOURCES`.
- Copied into the generated module directory and included by the generated module interface unit during `generate-cxx-modules`.

## Risks
- Export drift is the main risk: adding, removing, or renaming a header declaration without updating this fragment changes module/header parity.
- Incorrect feature guards can export names in language modes or platform configurations where the declarations do not exist.
- Fragments with ranges or version-gated facilities must preserve nested namespace structure so module users see the same lookup behavior as header users.

## Test/Build Signals
- Build signal: `generate-cxx-modules` should copy this fragment and the generated module interface should compile when it includes it.
- Test signal: importing `std` should make the listed `future` facilities reachable in the expected namespace and language mode.
