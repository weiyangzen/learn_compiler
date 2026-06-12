# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/cas_non_power_of_2.pass.cpp

## Purpose
This libc++ generic atomics test regresses compare-exchange behavior for trivially copyable object sizes that are not powers of two.

## Important APIs/Data Structures
- Primary API: `std::atomic<S<N>>::compare_exchange_strong` for odd-sized structs.
- The file uses `<atomic>` specializations, type traits, and direct assertions to encode the standard contract under test.
- Commented synopsis entries in the source include: The ARM Picolibc build does not include implementations of __atomic_load or, __atomic_compare_exchange: https://github.com/llvm/llvm-project/issues/191388.
- Custom structs or helper templates are local to the file when needed for layout, throwing, or non-power-of-two-size coverage.

## Control Flow
- `main` instantiates odd-sized struct cases, performs compare-exchange operations, and uses byte comparison to verify expected object replacement.

## Dependencies
- Standard headers used here: atomic, cstring, cassert.
- Test support dependencies: none beyond the standard library and libc++ test support headers visible in the file.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.types.generic`.
- Complements the `atomic_ref`, flag, fence, and floating-point specialization tests by covering the primary `std::atomic<T>` template and standard typedefs.
- Platform and language-mode lit metadata control when target-specific atomic support is expected.

## Risks
- Generic atomic behavior is target-sensitive for lock-free queries, object size, alignment, and compiler builtin support.
- The test has compiler-version and platform exclusions because support for non-power-of-two compare-exchange depends on compiler/runtime atomic builtins.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: XFAIL: clang-21, apple-clang-21; UNSUPPORTED: c++03; UNSUPPORTED: clang-22; UNSUPPORTED: LIBCXX-PICOLIBC-FIXME.
